# Future Plan (PoA)

This document outlines the roadmap for the Naruto Themed Website project. Phase 1 is considered complete, delivering the core visual structure and responsiveness. Phase 2 focuses on interactivity and data management.

## Phase 1: Static Structure & Design (Complete)
*   [x] **HTML Structure**: Semantic HTML5 layout (Header, Characters section, Info section).
*   [x] **Visual Design**: Dark theme with purple/orange accents matching the theme.
*   [x] **Animations**: CSS Keyframe animations for header and section transitions (`showTop`, `showBottom`).
*   [x] **Responsiveness**: Mobile-first media queries for character grids.
*   [x] **Documentation**: Comprehensive README and codebase documentation.

## Phase 2: Interactivity & Features (Planned)
*   [ ] **Search Functionality**:
    *   Implement logic in `js/script.js` to filter the character grid based on the input in the header.
    *   Add event listeners to the search input field.
*   [ ] **Dynamic Data Loading**:
    *   Move character data from hardcoded HTML to a JSON object or array in JavaScript.
    *   Dynamically generate HTML elements for characters using JavaScript.
*   [ ] **API Integration**:
    *   Connect to a public Naruto API (e.g., NarutoDB or similar) to fetch real character data.
    *   Handle loading states and errors.
*   [ ] **Character Details**:
    *   Create a modal or separate page to show detailed information when a character card is clicked.
*   [ ] **Theme Toggle**:
    *   Add a toggle for Light/Dark mode users.
