# Reusable Stimulus Controllers

Generic controllers you can copy to any Rails project. 62% of Fizzy's 52 controllers are reusable.

## Design Rules

1. **Single responsibility** - One behavior per controller
2. **Configuration via values/classes** - `static values`, `static classes`
3. **Events for communication** - `this.dispatch("show")`
4. **Private methods with `#`** - `this.#handleSubmitEnd()`
5. **Small file size** - Most under 50 lines

## Copy-to-Clipboard (25 lines)

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = { content: String }
  static classes = [ "success" ]

  async copy(event) {
    event.preventDefault()
    this.reset()

    try {
      await navigator.clipboard.writeText(this.contentValue)
      this.element.classList.add(this.successClass)
    } catch {}
  }

  reset() {
    this.element.classList.remove(this.successClass)
    this.#forceReflow()
  }

  #forceReflow() {
    this.element.offsetWidth
  }
}
```

Usage:
```html
<button data-controller="copy-to-clipboard"
        data-copy-to-clipboard-content-value="https://example.com/share"
        data-copy-to-clipboard-success-class="copied"
        data-action="click->copy-to-clipboard#copy">
  Copy Link
</button>
```

## Auto-Click (7 lines)

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  connect() {
    this.element.click()
  }
}
```

## Element Removal (7 lines)

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  remove() {
    this.element.remove()
  }
}
```

Usage:
```html
<div data-controller="element-removal">
  <button data-action="element-removal#remove">Dismiss</button>
</div>
```

## Toggle Class (31 lines)

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static classes = [ "toggle" ]
  static targets = [ "checkbox" ]

  toggle() {
    this.element.classList.toggle(this.toggleClass)
  }

  add() {
    this.element.classList.add(this.toggleClass)
  }

  remove() {
    this.element.classList.remove(this.toggleClass)
  }

  checkAll() {
    this.checkboxTargets.forEach(checkbox => checkbox.checked = true)
  }

  checkNone() {
    this.checkboxTargets.forEach(checkbox => checkbox.checked = false)
  }
}
```

## Auto-Resize Textarea (32 lines)

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = { minHeight: { type: Number, default: 0 } }

  connect() { this.resize() }

  resize() {
    this.element.style.height = "auto"
    const newHeight = Math.max(this.minHeightValue, this.element.scrollHeight)
    this.element.style.height = `${newHeight}px`
  }

  reset() {
    this.element.style.height = "auto"
  }
}
```

Usage:
```html
<textarea data-controller="autoresize"
          data-autoresize-min-height-value="100"
          data-action="input->autoresize#resize"></textarea>
```

## Hotkey (25 lines)

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  click(event) {
    if (this.#isClickable && !this.#shouldIgnore(event)) {
      event.preventDefault()
      this.element.click()
    }
  }

  focus(event) {
    if (this.#isClickable && !this.#shouldIgnore(event)) {
      event.preventDefault()
      this.element.focus()
    }
  }

  #shouldIgnore(event) {
    return event.defaultPrevented || event.target.closest("input, textarea, lexxy-editor")
  }

  get #isClickable() {
    return getComputedStyle(this.element).pointerEvents !== "none"
  }
}
```

Usage:
```html
<button data-controller="hotkey" 
        data-action="keydown.n@window->hotkey#click">
  New Card (N)
</button>
```

## Local Time (55 lines)

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = {
    datetime: String,
    format: { type: String, default: "time-or-date" }
  }

  connect() { this.render() }

  render() {
    const datetime = new Date(this.datetimeValue)
    const formattedDate = this.#format(datetime)
    this.element.textContent = formattedDate
  }

  #format(datetime) {
    const now = new Date()
    const isToday = datetime.toDateString() === now.toDateString()

    switch (this.formatValue) {
      case "time-or-date":
        return isToday ? this.#formatTime(datetime) : this.#formatDate(datetime)
      case "time":
        return this.#formatTime(datetime)
      case "date":
        return this.#formatDate(datetime)
      default:
        return datetime.toLocaleString()
    }
  }

  #formatTime(datetime) {
    return datetime.toLocaleTimeString(undefined, { hour: "numeric", minute: "2-digit" })
  }

  #formatDate(datetime) {
    return datetime.toLocaleDateString(undefined, { month: "short", day: "numeric" })
  }
}
```

## Fetch on Visible (28 lines)

Lazy load content when element scrolls into view:

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = { url: String, threshold: { type: Number, default: 0.1 } }

  connect() {
    this.observer = new IntersectionObserver(
      entries => entries.forEach(entry => { if (entry.isIntersecting) this.fetch() }),
      { threshold: this.thresholdValue }
    )
    this.observer.observe(this.element)
  }

  disconnect() {
    this.observer?.disconnect()
  }

  async fetch() {
    this.observer.disconnect()
    const response = await fetch(this.urlValue)
    this.element.innerHTML = await response.text()
  }
}
```

## Dialog (64 lines)

Native HTML `<dialog>` management:

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = [ "dialog" ]
  static values = { modal: { type: Boolean, default: false } }

  connect() {
    this.dialogTarget.setAttribute("aria-hidden", "true")
  }

  open() {
    if (this.modalValue) {
      this.dialogTarget.showModal()
    } else {
      this.dialogTarget.show()
    }
    this.dialogTarget.setAttribute("aria-hidden", "false")
    this.dispatch("show")
  }

  toggle() {
    this.dialogTarget.open ? this.close() : this.open()
  }

  close() {
    this.dialogTarget.close()
    this.dialogTarget.setAttribute("aria-hidden", "true")
    this.dispatch("close")
  }

  closeOnClickOutside({ target }) {
    if (!this.element.contains(target)) this.close()
  }
}
```

## Lightbox (35 lines)

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = [ "caption", "dialog", "zoomedImage" ]

  open(event) {
    this.dialogTarget.showModal()
    this.#set(event.target.closest("a"))
  }

  handleTransitionEnd(event) {
    if (event.target === this.dialogTarget && !this.dialogTarget.open) {
      this.reset()
    }
  }

  reset() {
    this.zoomedImageTarget.src = ""
    this.captionTarget.innerText = ""
  }

  #set(target) {
    this.zoomedImageTarget.src = target.href
    const caption = target.dataset.lightboxCaptionValue
    if (caption) this.captionTarget.innerText = caption
  }
}
```

## Local Save (59 lines)

Auto-save form content to localStorage:

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = { key: String }
  static targets = [ "input" ]

  connect() {
    this.restore()
  }

  save() {
    clearTimeout(this.timeout)
    this.timeout = setTimeout(() => this.#persist(), 300)
  }

  submit({ detail: { success } }) {
    if (success) localStorage.removeItem(this.keyValue)
  }

  restore() {
    const content = localStorage.getItem(this.keyValue)
    if (content && this.inputTarget.value === "") {
      this.inputTarget.value = content
    }
  }

  #persist() {
    const content = this.inputTarget.value
    if (content) {
      localStorage.setItem(this.keyValue, content)
    } else {
      localStorage.removeItem(this.keyValue)
    }
  }
}
```

## Form Controller (92 lines)

Form utilities:
- Debounced submission
- IME composition handling
- Input validation before submit
- Duplicate submission prevention

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = { 
    debounce: { type: Number, default: 300 },
    submitting: { type: Boolean, default: false }
  }

  submit() {
    if (this.submittingValue) return
    
    clearTimeout(this.timeout)
    this.timeout = setTimeout(() => {
      if (!this.#composing) {
        this.#doSubmit()
      }
    }, this.debounceValue)
  }

  submitNow() {
    if (this.submittingValue) return
    clearTimeout(this.timeout)
    this.#doSubmit()
  }

  compositionstart() {
    this.#composing = true
  }

  compositionend() {
    this.#composing = false
  }

  #doSubmit() {
    if (this.element.reportValidity()) {
      this.submittingValue = true
      this.element.requestSubmit()
    }
  }

  #composing = false
}
```

## Key Patterns

1. **Stimulus Values for Configuration** - Not data attributes parsed manually
2. **Stimulus Classes for Styling** - CSS classes are configurable
3. **Dispatch for Communication** - `this.dispatch("show")` lets parent controllers listen
4. **Private Methods with #** - Modern JS private fields
5. **Early Returns** - `if (!condition) return` for guard clauses
6. **No Dependencies** - Vanilla JS, no jQuery, no utilities
