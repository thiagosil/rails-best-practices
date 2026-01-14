# Authentication Without Devise

Custom passwordless magic link auth in ~150 lines.

## Authentication Concern

```ruby
module Authentication
  extend ActiveSupport::Concern

  included do
    before_action :require_account
    before_action :require_authentication
    helper_method :authenticated?
  end

  class_methods do
    def allow_unauthenticated_access(**options)
      skip_before_action :require_authentication, **options
      before_action :resume_session, **options
    end
  end

  private
    def authenticated?
      Current.identity.present?
    end

    def require_authentication
      resume_session || authenticate_by_bearer_token || request_authentication
    end

    def resume_session
      if session = find_session_by_cookie
        set_current_session session
      end
    end

    def find_session_by_cookie
      Session.find_signed(cookies.signed[:session_token])
    end

    def start_new_session_for(identity)
      identity.sessions.create!(
        user_agent: request.user_agent,
        ip_address: request.remote_ip
      ).tap { |session| set_current_session session }
    end

    def set_current_session(session)
      Current.session = session
      cookies.signed.permanent[:session_token] = {
        value: session.signed_id,
        httponly: true,
        same_site: :lax
      }
    end

    def authenticate_by_bearer_token
      if token = request.authorization&.match(/^Bearer (.+)$/)&.[](1)
        if access_token = AccessToken.find_by_token(token)
          set_current_session_from_access_token(access_token)
        end
      end
    end

    def request_authentication
      redirect_to new_session_path
    end
end
```

## Session Model

```ruby
class Session < ApplicationRecord
  belongs_to :identity
  
  # Uses Rails signed_id for secure cookie storage
end
```

## Magic Link Model

```ruby
class MagicLink < ApplicationRecord
  CODE_LENGTH = 6
  EXPIRATION_TIME = 15.minutes

  belongs_to :identity

  enum :purpose, %w[sign_in sign_up], prefix: :for, default: :sign_in

  scope :active, -> { where(expires_at: Time.current...) }
  scope :stale, -> { where(expires_at: ..Time.current) }

  before_validation :generate_code, on: :create
  before_validation :set_expiration, on: :create

  def self.consume(code)
    active.find_by(code: Code.sanitize(code))&.consume
  end

  def consume
    destroy
    self
  end

  private
    def generate_code
      self.code = Code.generate
    end

    def set_expiration
      self.expires_at = EXPIRATION_TIME.from_now
    end
end
```

## Code Generation

```ruby
class MagicLink::Code
  LENGTH = 6
  
  def self.generate
    SecureRandom.random_number(10**LENGTH).to_s.rjust(LENGTH, "0")
  end

  def self.sanitize(code)
    code.to_s.gsub(/\D/, "").first(LENGTH)
  end
end
```

## Identity Model

```ruby
class Identity < ApplicationRecord
  has_many :sessions, dependent: :destroy
  has_many :magic_links, dependent: :destroy
  has_many :users, dependent: :destroy

  validates :email_address, format: { with: URI::MailTo::EMAIL_REGEXP }

  normalizes :email_address, with: ->(email) { email.strip.downcase }

  def send_magic_link(for: :sign_in)
    magic_links.create!(purpose: for.to_s).tap do |link|
      MagicLinkMailer.public_send("#{for}_instructions", link).deliver_later
    end
  end
end
```

## Sessions Controller

```ruby
class SessionsController < ApplicationController
  allow_unauthenticated_access

  def new
  end

  def create
    if identity = Identity.find_by(email_address: params[:email_address])
      identity.send_magic_link
      redirect_to verify_session_path(email_address: identity.email_address)
    else
      redirect_to new_signup_path(email_address: params[:email_address])
    end
  end

  def verify
    @email_address = params[:email_address]
  end

  def confirm
    if magic_link = MagicLink.consume(params[:code])
      start_new_session_for magic_link.identity
      redirect_to root_path
    else
      redirect_to verify_session_path, alert: "Invalid or expired code"
    end
  end

  def destroy
    Current.session.destroy
    redirect_to new_session_path
  end
end
```

## Magic Link Mailer

```ruby
class MagicLinkMailer < ApplicationMailer
  def sign_in_instructions(magic_link)
    @magic_link = magic_link
    @identity = @magic_link.identity
    mail to: @identity.email_address,
         subject: "Your sign-in code is #{@magic_link.code}"
  end

  def sign_up_instructions(magic_link)
    @magic_link = magic_link
    @identity = @magic_link.identity
    mail to: @identity.email_address,
         subject: "Complete your signup - code #{@magic_link.code}"
  end
end
```

## Signup Form Object

```ruby
class Signup
  include ActiveModel::Model
  include ActiveModel::Attributes
  include ActiveModel::Validations

  attr_accessor :full_name, :email_address, :identity

  validates :email_address, format: { with: URI::MailTo::EMAIL_REGEXP }, on: :identity_creation
  validates :full_name, :identity, presence: true, on: :completion

  def create_identity
    @identity = Identity.find_or_create_by!(email_address: email_address)
    @identity.send_magic_link for: :sign_up
  end

  def complete
    if valid?(:completion)
      create_account
      true
    end
  end

  private
    def create_account
      Account.transaction do
        account = Account.create!(name: full_name)
        identity.users.create!(account: account, name: full_name)
      end
    end
end
```

## Migrations

```ruby
create_table :identities do |t|
  t.string :email_address, null: false
  t.timestamps
  t.index :email_address, unique: true
end

create_table :sessions do |t|
  t.references :identity, null: false
  t.string :user_agent
  t.string :ip_address
  t.timestamps
end

create_table :magic_links do |t|
  t.references :identity, null: false
  t.string :code, null: false
  t.string :purpose, default: "sign_in"
  t.datetime :expires_at, null: false
  t.timestamps
  t.index [:code, :expires_at]
end
```

## Why Not Devise?

1. **Simpler** - ~150 lines vs thousands
2. **Passwordless** - No password storage liability
3. **Understandable** - You can read all the code
4. **Customizable** - Easy to modify for your needs
5. **No dependencies** - Just Rails + `bcrypt` (if needed)
