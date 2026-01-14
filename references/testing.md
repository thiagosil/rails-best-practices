# Testing Approach

Minitest with fixtures. Tests ship with features.

## Why Minitest

- Simpler than RSpec
- Faster execution
- Ships with Rails
- Less DSL to learn

## Model Tests

```ruby
class CardTest < ActiveSupport::TestCase
  setup do
    Current.session = sessions(:david)
  end

  test "create assigns a number to the card" do
    card = Card.create!(title: "Test", board: boards(:writebook), creator: users(:david))
    assert_equal accounts("37s").reload.cards_count, card.number
  end

  test "closed scope" do
    assert_equal [cards(:shipping)], Card.closed
  end

  test "close creates a closure" do
    card = cards(:logo)
    
    assert_changes -> { card.reload.closed? }, from: false, to: true do
      card.close
    end
    
    assert_equal users(:david), card.closed_by
  end
end
```

## Integration Tests

```ruby
class Cards::ClosuresControllerTest < ActionDispatch::IntegrationTest
  setup do
    sign_in_as :kevin
  end

  test "create closes the card" do
    card = cards(:logo)

    assert_changes -> { card.reload.closed? }, from: false, to: true do
      post card_closure_path(card), as: :turbo_stream
    end
  end

  test "destroy reopens the card as JSON" do
    card = cards(:shipping)
    assert card.closed?

    delete card_closure_path(card), as: :json

    assert_response :no_content
    assert_not card.reload.closed?
  end
end
```

## Fixtures Over Factories

```yaml
# test/fixtures/cards.yml
logo:
  account: 37s
  board: writebook
  creator: david
  title: "Logo Design"
  number: 1
  status: published

shipping:
  account: 37s
  board: writebook
  creator: david
  title: "Shipping"
  number: 2
  status: published
```

```yaml
# test/fixtures/users.yml
david:
  account: 37s
  identity: david
  name: David
  admin: true

kevin:
  account: 37s
  identity: kevin
  name: Kevin
  admin: false
```

## Test Helpers

```ruby
# test/test_helper.rb
class ActiveSupport::TestCase
  fixtures :all
  
  def sign_in_as(user_name)
    user = users(user_name)
    Current.session = user.identity.sessions.create!
  end
end

class ActionDispatch::IntegrationTest
  def sign_in_as(user_name)
    user = users(user_name)
    session = user.identity.sessions.create!
    cookies[:session_token] = session.signed_id
  end
end
```

## Security Tests Include Regression Tests

```ruby
test "escapes html in comment body" do
  users(:david).update! name: "<em>Injected</em>"
  @card.toggle_assignment users(:kevin)

  comment = @card.comments.last
  html = comment.body.body.to_html
  assert_includes html, "&lt;em&gt;Injected&lt;/em&gt;"  # Escaped!
  refute_includes html, "<em>Injected</em>"              # Not raw!
end
```

## Test Assertions

Use Rails built-in assertions:

```ruby
# State changes
assert_changes -> { card.reload.closed? }, from: false, to: true do
  card.close
end

# Difference counts
assert_difference -> { Comment.count }, 1 do
  post card_comments_path(@card), params: { comment: { body: "Hello" } }
end

# No changes
assert_no_difference -> { User.count } do
  post signups_path, params: { signup: { email: "" } }
end

# Response codes
assert_response :success
assert_response :no_content
assert_response :redirect

# Redirects
assert_redirected_to root_path
```

## Test Naming Convention

Use descriptive names that read as sentences:

```ruby
test "create assigns a number to the card"
test "closed scope returns only closed cards"
test "destroy reopens the card"
test "cannot close without permission"
```

## What Tests Ship Together

Tests are in the same commit as features:

```
commit fa118a7 - "Add validation for the join code usage limit"
  app/models/account/join_code.rb
  app/controllers/account/join_codes_controller.rb
  test/controllers/accounts/join_codes_controller_test.rb
```

## Testing Philosophy

1. **Ship complete** - Code + tests + migrations in one commit
2. **Fixtures are deterministic** - Same data every run
3. **Integration over unit** - Test the full stack
4. **Prove the fix** - Security fixes include regression tests
5. **Keep it simple** - Minitest over RSpec complexity
