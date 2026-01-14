# Rails Best Practices (37signals Style)

An [Agent Skill](https://github.com/anthropics/agent-skills) for building Rails applications following 37signals/DHH patterns, extracted from analysis of the [Fizzy](https://github.com/basecamp/fizzy) codebase.

## Installation

### Claude Code

```bash
mkdir -p .claude/skills
curl -L https://github.com/YOUR_USERNAME/rails-best-practices/archive/main.tar.gz | tar -xz --strip-components=1 -C .claude/skills
```

### Manual

Copy the `SKILL.md` and `references/` folder to your agent's skills directory.

## What's Inside

| File | Content |
|------|---------|
| `SKILL.md` | Core philosophy, quick reference patterns |
| `references/controllers.md` | Controller concerns, scoping, authorization, HTTP caching |
| `references/models.md` | Model concerns, scopes, events, callbacks, POROs |
| `references/authentication.md` | Passwordless magic link auth (~150 lines) |
| `references/hotwire.md` | Turbo Streams, caching, view helpers, jobs |
| `references/css.md` | Modern CSS with layers, OKLCH, native nesting |
| `references/testing.md` | Minitest patterns, fixtures over factories |
| `references/stimulus-catalog.md` | 10+ reusable Stimulus controllers |

## Core Philosophy

1. **Rich domain models** over service objects
2. **CRUD controllers** over custom actions  
3. **Concerns** for horizontal code sharing
4. **Records as state** over boolean columns
5. **Database-backed everything** (no Redis)
6. **Build it yourself** before reaching for gems

## Quick Example

```ruby
# BAD: Custom actions
resources :cards do
  post :close
  post :reopen
end

# GOOD: New resources for state changes
resources :cards do
  resource :closure      # POST to close, DELETE to reopen
  resource :pin          # POST to pin, DELETE to unpin
end
```

## What to Avoid

| Pattern | Why |
|---------|-----|
| `devise` | Auth is ~150 lines of custom code |
| `pundit`/`cancancan` | Authorization lives in models |
| `sidekiq` + Redis | Use Solid Queue (database-backed) |
| `rspec` | Minitest is simpler and faster |
| Service objects | Rich models instead |

## Credits

- Patterns extracted from [Fizzy](https://github.com/basecamp/fizzy) by 37signals
- Original analysis by [Marc Köhlbrugge](https://gist.github.com/marckohlbrugge/d363fb90c89f71bd0c816d24d7642aca)
- Skill format follows [Agent Skills](https://github.com/anthropics/agent-skills) specification

## License

MIT
