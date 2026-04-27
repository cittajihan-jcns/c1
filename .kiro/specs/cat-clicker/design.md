# Design Document: Cat Clicker

## Overview

A single-page web application built with HTML5, CSS, and JavaScript where users can click on a cat image to trigger random animated reactions. The app tracks the total click count and displays fun reaction messages/animations each time the cat is clicked, providing an engaging and lighthearted user experience.

The application is entirely client-side with no backend dependencies — a single `index.html` file containing all HTML, CSS, and JavaScript.

## Architecture

```mermaid
graph TD
    A[index.html] --> B[HTML Structure]
    A --> C[CSS Styles]
    A --> D[JavaScript Logic]
    B --> E[Cat Display Area]
    B --> F[Click Counter]
    B --> G[Reaction Display]
    D --> H[Event Listener]
    D --> I[Reaction Engine]
    D --> J[Animation Controller]
    H --> I
    I --> J
    I --> F
    J --> G
```

## Sequence Diagrams

### Main Click Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Cat Element
    participant RE as Reaction Engine
    participant AC as Animation Controller
    participant UI as UI Display

    U->>C: click()
    C->>RE: triggerReaction()
    RE->>RE: pickRandomReaction()
    RE->>AC: playAnimation(reaction)
    RE->>UI: updateCounter(count)
    AC->>UI: showReactionText(text)
    AC->>C: applyAnimationClass(cssClass)
    AC-->>C: removeAnimationClass() [after timeout]
    UI-->>U: display updated state
```

## Components and Interfaces

### Component 1: Cat Display

**Purpose**: Renders the clickable cat image and handles click events.

**Interface**:
```javascript
// DOM element: #cat-container
// Clickable area wrapping the cat image and emoji

catContainer.addEventListener('click', handleCatClick)
```

**Responsibilities**:
- Display the cat (CSS art or emoji-based)
- Receive click events and delegate to the Reaction Engine
- Apply CSS animation classes during reactions

### Component 2: Reaction Engine

**Purpose**: Selects a random reaction from the pool and coordinates the response.

**Interface**:
```javascript
function getRandomReaction() // returns Reaction object
function handleCatClick(event) // main click handler
```

**Responsibilities**:
- Maintain the pool of possible reactions
- Pick a random reaction on each click
- Increment and persist the click counter
- Trigger the Animation Controller

### Component 3: Animation Controller

**Purpose**: Applies visual and textual feedback for a reaction.

**Interface**:
```javascript
function showReaction(reaction) // displays text + animation
function clearReaction()        // resets state after timeout
```

**Responsibilities**:
- Display the reaction text/emoji in the reaction bubble
- Add/remove CSS animation classes on the cat element
- Auto-clear the reaction after a set duration

### Component 4: Click Counter

**Purpose**: Tracks and displays the total number of clicks.

**Interface**:
```javascript
function incrementCounter()     // adds 1 to count
function renderCounter(count)   // updates DOM display
```

**Responsibilities**:
- Maintain click count in memory
- Update the counter display in the DOM

## Data Models

### Reaction

```javascript
const reaction = {
  text: String,       // e.g. "Purrr~ 😻"
  emoji: String,      // e.g. "😸"
  animationClass: String  // CSS class e.g. "shake", "bounce", "spin"
}
```

### Reaction Pool

```javascript
const REACTIONS = [
  { text: "Purrr~ 😻",        emoji: "😻", animationClass: "bounce"  },
  { text: "Hiss! 🙀",          emoji: "🙀", animationClass: "shake"   },
  { text: "Meow! 😺",          emoji: "😺", animationClass: "wiggle"  },
  { text: "Zzz... 😴",         emoji: "😴", animationClass: "wobble"  },
  { text: "Feed me! 😾",       emoji: "😾", animationClass: "shake"   },
  { text: "I'm a cat 🐱",      emoji: "🐱", animationClass: "spin"    },
  { text: "Nya~ 💕",           emoji: "😽", animationClass: "bounce"  },
  { text: "*knocks things off* 😈", emoji: "😈", animationClass: "wiggle" }
]
```

### App State

```javascript
const state = {
  clickCount: Number,       // total clicks
  currentReaction: Reaction | null,
  isAnimating: Boolean      // prevents overlapping animations
}
```

## Algorithmic Pseudocode

### Main Click Handler

```pascal
PROCEDURE handleCatClick(event)
  INPUT: click event
  OUTPUT: updated UI

  BEGIN
    IF state.isAnimating THEN
      RETURN  // debounce: ignore rapid clicks during animation
    END IF

    state.isAnimating ← true
    state.clickCount ← state.clickCount + 1

    reaction ← getRandomReaction()
    state.currentReaction ← reaction

    renderCounter(state.clickCount)
    showReaction(reaction)

    WAIT ANIMATION_DURATION milliseconds
    clearReaction()
    state.isAnimating ← false
  END
END PROCEDURE
```

### Random Reaction Selector

```pascal
PROCEDURE getRandomReaction()
  INPUT: none
  OUTPUT: Reaction object

  BEGIN
    index ← FLOOR(RANDOM() * LENGTH(REACTIONS))
    RETURN REACTIONS[index]
  END
END PROCEDURE
```

**Preconditions:**
- `REACTIONS` array is non-empty

**Postconditions:**
- Returns a valid `Reaction` object from the pool
- Each reaction has equal probability of selection

### Show Reaction

```pascal
PROCEDURE showReaction(reaction)
  INPUT: reaction of type Reaction
  OUTPUT: updated DOM

  BEGIN
    reactionBubble.textContent ← reaction.text
    reactionBubble.classList.add("visible")
    catElement.classList.add(reaction.animationClass)
  END
END PROCEDURE
```

### Clear Reaction

```pascal
PROCEDURE clearReaction()
  INPUT: none
  OUTPUT: reset DOM state

  BEGIN
    reactionBubble.classList.remove("visible")
    FOR each animClass IN ["bounce", "shake", "wiggle", "wobble", "spin"] DO
      catElement.classList.remove(animClass)
    END FOR
    state.currentReaction ← null
  END
END PROCEDURE
```

## Key Functions with Formal Specifications

### `getRandomReaction()`

```javascript
function getRandomReaction() {
  const index = Math.floor(Math.random() * REACTIONS.length)
  return REACTIONS[index]
}
```

**Preconditions:**
- `REACTIONS.length > 0`

**Postconditions:**
- Returns a `Reaction` object where `0 <= index < REACTIONS.length`
- All reactions have equal probability `1 / REACTIONS.length`

### `handleCatClick(event)`

```javascript
function handleCatClick(event) {
  if (state.isAnimating) return
  state.isAnimating = true
  state.clickCount++
  const reaction = getRandomReaction()
  renderCounter(state.clickCount)
  showReaction(reaction)
  setTimeout(() => {
    clearReaction()
    state.isAnimating = false
  }, ANIMATION_DURATION)
}
```

**Preconditions:**
- `state` is initialized
- `REACTIONS` is non-empty

**Postconditions:**
- `state.clickCount` is incremented by exactly 1
- A reaction is displayed for `ANIMATION_DURATION` ms
- `state.isAnimating` returns to `false` after timeout

**Loop Invariants:** N/A

### `renderCounter(count)`

```javascript
function renderCounter(count) {
  counterEl.textContent = `Clicks: ${count}`
}
```

**Preconditions:**
- `count >= 0`
- `counterEl` exists in DOM

**Postconditions:**
- DOM counter displays the exact value of `count`

## Example Usage

```javascript
// Initialize app on DOM ready
document.addEventListener('DOMContentLoaded', () => {
  const catContainer = document.getElementById('cat-container')
  catContainer.addEventListener('click', handleCatClick)
})

// Example reaction cycle
// User clicks cat →
// state.clickCount: 0 → 1
// reaction: { text: "Purrr~ 😻", animationClass: "bounce" }
// cat gets class "bounce" for 600ms
// reaction bubble shows "Purrr~ 😻" for 600ms
// counter shows "Clicks: 1"
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: getRandomReaction selalu mengembalikan anggota Reaction_Pool

*For any* pemanggilan `getRandomReaction()`, objek Reaction yang dikembalikan SHALL selalu merupakan anggota dari array `REACTIONS` dan memiliki field `text`, `emoji`, dan `animationClass` yang valid.

**Validates: Requirements 2.1, 2.3**

---

### Property 2: showReaction menerapkan animationClass yang benar pada Cat_Element

*For any* Reaction yang dipilih dari Reaction_Pool, setelah `showReaction(reaction)` dipanggil, Cat_Element SHALL memiliki `reaction.animationClass` sebagai kelas CSS aktif.

**Validates: Requirements 3.1**

---

### Property 3: showReaction menampilkan teks reaksi yang benar di Reaction_Bubble

*For any* Reaction yang dipilih dari Reaction_Pool, setelah `showReaction(reaction)` dipanggil, Reaction_Bubble SHALL menampilkan `reaction.text` dan memiliki kelas `visible`.

**Validates: Requirements 4.1, 4.2**

---

### Property 4: clearReaction mereset semua state visual

*For any* Reaction yang sebelumnya diterapkan, setelah `clearReaction()` dipanggil, Cat_Element SHALL tidak memiliki kelas CSS animasi manapun (`bounce`, `shake`, `wiggle`, `wobble`, `spin`) dan Reaction_Bubble SHALL tidak memiliki kelas `visible`.

**Validates: Requirements 3.3, 3.4, 4.3**

---

### Property 5: Setiap klik valid menambah clickCount sebesar tepat 1

*For any* nilai `state.clickCount` awal dan kondisi `isAnimating === false`, setelah satu klik valid diproses, `state.clickCount` SHALL bertambah sebesar tepat 1.

**Validates: Requirements 5.1**

---

### Property 6: renderCounter mencerminkan nilai count yang tepat di DOM

*For any* nilai `count` non-negatif, setelah `renderCounter(count)` dipanggil, elemen counter di DOM SHALL menampilkan nilai `count` tersebut secara akurat.

**Validates: Requirements 5.2**

---

### Property 7: clickCount meningkat secara monoton

*For any* urutan klik valid, nilai `state.clickCount` SHALL selalu meningkat (tidak pernah berkurang) dan selalu berupa bilangan bulat non-negatif.

**Validates: Requirements 5.3, 5.4**

---

### Property 8: Debounce mencegah mutasi state saat animasi berjalan

*For any* state aplikasi di mana `isAnimating === true`, pemanggilan `handleCatClick()` SHALL tidak mengubah `state.clickCount`, `state.currentReaction`, maupun `state.isAnimating`.

**Validates: Requirements 6.1**

## Error Handling

### Error Scenario 1: Empty Reactions Array

**Condition**: `REACTIONS` array is empty or undefined  
**Response**: Guard check at startup; log warning and use a fallback reaction  
**Recovery**: App continues with a default `{ text: "Meow!", animationClass: "bounce" }` reaction

### Error Scenario 2: DOM Element Not Found

**Condition**: `getElementById` returns `null` for cat or counter elements  
**Response**: Early return with `console.error` message  
**Recovery**: App does not crash; missing elements are skipped gracefully

### Error Scenario 3: Rapid Clicking

**Condition**: User clicks faster than `ANIMATION_DURATION`  
**Response**: `isAnimating` flag blocks new reactions until current one completes  
**Recovery**: Smooth single-reaction display without visual glitches

## Testing Strategy

### Unit Testing Approach

- Test `getRandomReaction()` returns a valid reaction from the pool across many calls
- Test `renderCounter()` updates DOM text correctly for various count values
- Test `handleCatClick()` increments counter exactly once per valid click

### Property-Based Testing Approach

**Property Test Library**: fast-check

- Property: `getRandomReaction()` always returns an element of `REACTIONS` for any random seed
- Property: `state.clickCount` is always a non-negative integer after any sequence of clicks
- Property: After `clearReaction()`, cat element has none of the animation CSS classes

### Integration Testing Approach

- Simulate click events on `#cat-container` and verify counter increments and reaction bubble appears
- Verify rapid clicks (< `ANIMATION_DURATION` apart) do not stack animations

## Performance Considerations

- All assets are inline (no external requests) — instant load
- `setTimeout` cleanup ensures no memory leaks from lingering animation states
- CSS animations use `transform` and `opacity` for GPU-accelerated rendering

## Security Considerations

- No user input is accepted or rendered as HTML — no XSS risk
- No external scripts or CDN dependencies — no supply chain risk
- Fully static, client-side only — no server attack surface

## Dependencies

- None — pure HTML5, CSS3, and vanilla JavaScript
- No frameworks, no build tools, no package manager required
