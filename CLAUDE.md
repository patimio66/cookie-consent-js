# CLAUDE.md - AI Assistant Guide for cookie-consent-js

## Project Overview

**cookie-consent-js** is a lightweight, dependency-free JavaScript library for handling GDPR/EU cookie consent compliance. It provides a modal dialog that allows users to accept or reject tracking cookies in accordance with German and EU law (EuGH, 1.10.2019 – C-673/17).

### Key Characteristics
- **Zero dependencies**: No external libraries required
- **Framework agnostic**: Works with vanilla HTML or frameworks like Bootstrap
- **Lightweight**: Single JavaScript file (~160 lines) with CSS/SCSS styling
- **Multi-language**: Built-in support for German and English, extensible for other languages
- **License**: MIT
- **Version**: 1.4.12
- **Author**: Stefan Haack (shaack.com)

### Repository
- **GitHub**: https://github.com/shaack/cookie-consent-js
- **npm**: https://www.npmjs.com/package/cookie-consent-js

---

## Repository Structure

```
cookie-consent-js/
├── src/                              # Source code
│   ├── cookie-consent.js            # Main JavaScript file (161 lines)
│   ├── cookie-consent.css           # Compiled CSS styles
│   └── cookie-consent.scss          # SCSS source for styling
├── examples/                         # Example implementations
│   ├── cookie-consent-example.html            # Plain HTML example
│   ├── cookie-consent-bootstrap-example.html  # Bootstrap 4 example
│   ├── cookie-consent-block-example.html      # blockAccess mode example
│   └── cookie-consent-callback.html           # postSelectionCallback example
├── test/                             # Test suite
│   ├── Test.js                      # Test cases using teevi
│   └── index.html                   # Test runner page
├── index.html                        # Project demo/landing page
├── package.json                      # npm package configuration
├── package-lock.json                 # Locked dependencies
├── README.md                         # User-facing documentation
├── LICENSE                           # MIT License
└── .gitignore                       # Git ignore rules

Ignored:
├── /.idea                           # IDE configuration
├── /node_modules                    # npm dependencies
└── *.css.map                        # CSS source maps
```

---

## Key Technologies & Tools

### Core
- **Pure JavaScript (ES5)**: No transpilation, runs directly in browsers
- **Vanilla CSS/SCSS**: Styling with SCSS source, compiled to CSS

### Development Dependencies
- **teevi** (v2.1.9): Lightweight testing framework
  - Used for unit tests in `test/Test.js`
  - ES6 module-based testing

### Build Process
- **No build step required** for the library itself
- SCSS can be compiled to CSS if styling changes are made
- Library is distributed as-is (pre-compiled CSS included)

---

## Code Architecture

### Main Component: `CookieConsent` Constructor Function

**Location**: `src/cookie-consent.js`

The library exports a single constructor function `CookieConsent` that encapsulates all functionality.

#### Key Design Patterns

1. **Constructor Pattern**: ES5-style constructor function (pre-ES6 class syntax)
2. **Configuration via Props**: All settings passed as a single object
3. **Cookie-based State Management**: Uses browser cookies to persist user choices
4. **Dynamic DOM Generation**: Modal is created and injected into DOM when needed
5. **Event-driven**: Uses native DOM event listeners

#### Internal Functions

The constructor contains several private helper functions:

- `setCookie(name, value, days)` - Sets a cookie with expiration
- `getCookie(name)` - Retrieves cookie value
- `removeCookie(name)` - Deletes a cookie
- `documentReady(fn)` - Ensures DOM is ready before execution
- `hideDialog()` - Hides the modal
- `showDialog()` - Shows or creates the modal

#### Public API

The CookieConsent instance exposes two public methods:

```javascript
cookieConsent.reset()           // Removes cookie and shows dialog again
cookieConsent.trackingAllowed() // Returns true if tracking was accepted
```

---

## Configuration Properties

### Default Configuration

```javascript
{
    buttonPrimaryClass: "btn btn-primary",        // Accept all button styling
    buttonSecondaryClass: "btn btn-secondary",    // Accept necessary button styling
    privacyPolicyUrl: "privacy-policy.html",      // URL to privacy policy
    autoShowModal: true,                          // Auto-show on page load if no cookie
    lang: navigator.language,                     // Browser language (auto-detected)
    blockAccess: false,                           // Block page access until choice made
    position: "right",                            // Position: "left" or "right"
    postSelectionCallback: undefined,             // Callback after user selection
    content: { /* language strings */ },          // Multi-language content
    cookieName: "cookie-consent-tracking-allowed", // Cookie name
    modalId: "cookieConsentModal"                 // DOM element ID
}
```

### Language Support

Built-in languages: `de` (German), `en` (English)

Language fallback logic:
1. Use `props.lang` if provided
2. Use `navigator.language` (extracts base language from locale, e.g., 'en' from 'en-US')
3. Fall back to 'en' if language not found in content

### Content Structure

Each language object contains:
- `title`: Modal header text
- `body`: Main explanatory text (use `--privacy-policy--` placeholder for link)
- `privacyPolicy`: Link text for privacy policy
- `buttonAcceptAll`: Accept all cookies button text
- `buttonAcceptTechnical`: Accept only necessary cookies button text

---

## Testing Strategy

### Test Framework: teevi

**Location**: `test/Test.js`

Tests use ES6 modules and import from teevi:
```javascript
import {describe, it, assert} from "../node_modules/teevi/src/teevi.js"
```

### Current Test Suite

The test file includes 5 test cases:

1. **Should display a dialog** - Verifies modal appears by default
2. **Should not display a dialog if autoShowModal is false** - Tests autoShowModal setting
3. **Should display the dialog on reset()** - Tests the reset() method
4. **Should write a cookie if accepted** - Tests "accept all" functionality
5. **Should write a cookie if not accepted** - Tests "accept necessary" functionality

### Test Utilities

`beforeEach()` function:
- Removes the consent cookie
- Removes the modal element from DOM
- Ensures clean state for each test

### Running Tests

1. Open `test/index.html` in a browser
2. Tests execute automatically
3. Results displayed on page

**Note**: No npm test script is configured. The package.json test script returns an error message.

---

## Development Workflow

### Making Changes

1. **Modify source files**:
   - JavaScript: `src/cookie-consent.js`
   - Styles: `src/cookie-consent.scss` (compile to CSS if changed)

2. **Test changes**:
   - Open `test/index.html` in browser
   - Verify all tests pass
   - Test in example files

3. **Update examples** if API changes

4. **Update README.md** with new features/changes

### Git Workflow

- Feature branches should follow pattern: `claude/[description]-[session-id]`
- Current branch: `claude/add-claude-documentation-01EaAHyeVHNHwPphFsdjPpuE`
- Commit messages should be descriptive
- Push to origin with: `git push -u origin <branch-name>`

### Version Management

Version is tracked in `package.json`. Current: `1.4.12`

Increment following semantic versioning:
- Patch: Bug fixes (1.4.x)
- Minor: New features, backward compatible (1.x.0)
- Major: Breaking changes (x.0.0)

---

## Code Conventions & Style

### JavaScript Style

1. **ES5 Syntax**: No ES6+ features (for maximum browser compatibility)
   - Use `var` instead of `let`/`const`
   - Use `function` instead of arrow functions
   - Use `for` loops instead of array methods when needed

2. **Naming Conventions**:
   - Constructor functions: PascalCase (`CookieConsent`)
   - Private functions: camelCase (`setCookie`, `getCookie`)
   - Public methods: camelCase (`reset`, `trackingAllowed`)
   - Variables: camelCase

3. **Cookie Settings**:
   - Always use `SameSite=Strict`
   - Always use `Path=/`
   - 365-day expiration for user preferences

4. **Error Handling**:
   - Silent failures (no explicit error throwing)
   - Graceful degradation
   - Fallback to defaults

### CSS/SCSS Style

- Class prefix: `cookie-consent-` or `.modal-`
- BEM-like naming for components
- Bootstrap-compatible button classes
- Responsive design considerations

### Documentation

- JSDoc-style headers with author, repository, license
- Inline comments for complex logic
- README.md as primary user documentation

---

## Common Tasks for AI Assistants

### Adding a New Language

1. Add language object to `this.props.content` in `src/cookie-consent.js`:
   ```javascript
   fr: {
       title: "Paramètres des cookies",
       body: "...",
       privacyPolicy: "politique de confidentialité",
       buttonAcceptAll: "Accepter tous les cookies",
       buttonAcceptTechnical: "N'accepter que les cookies nécessaires"
   }
   ```

2. Update README.md with new language example

### Modifying Styling

1. Edit `src/cookie-consent.scss`
2. Compile to CSS (or manually update `src/cookie-consent.css`)
3. Test in examples
4. Update README.md styling section if needed

### Adding Configuration Options

1. Add to default `this.props` object in constructor
2. Implement logic in appropriate function
3. Update README.md configuration section
4. Add test case in `test/Test.js`
5. Create example in `examples/` directory

### Debugging Issues

**Check these common points**:
- Cookie name conflicts
- DOM ready state
- Language detection logic
- CSS specificity conflicts
- Modal z-index issues
- Browser cookie restrictions

---

## Integration Patterns

### Client-Side Usage

```javascript
// Basic initialization
var cookieConsent = new CookieConsent({
    privacyPolicyUrl: "/privacy-policy.html"
})

// Check if tracking allowed
if (cookieConsent.trackingAllowed()) {
    // Initialize analytics
}

// Allow user to reset settings
// <a href="javascript:cookieConsent.reset()">Cookie settings</a>
```

### Server-Side Usage (PHP Example)

```php
<?php
if($_COOKIE['cookie-consent-tracking-allowed'] === 'true') {
    // Server-side tracking code
}
?>
```

The cookie can be read from any server-side language - just check if `cookie-consent-tracking-allowed` equals `"true"`.

---

## Important Notes for AI Assistants

### DO's

✅ **Maintain ES5 compatibility** - No modern JavaScript features
✅ **Preserve zero-dependency principle** - Don't add external libraries
✅ **Test all changes** - Use the test suite and examples
✅ **Update documentation** - Keep README.md in sync with code changes
✅ **Follow existing patterns** - Constructor function style, private functions
✅ **Consider i18n** - Multi-language support is a core feature
✅ **Respect cookie security** - Always use SameSite=Strict and Path=/

### DON'Ts

❌ **Don't use modern JS syntax** - No ES6+, stick to ES5
❌ **Don't add dependencies** - Zero dependencies is a key feature
❌ **Don't remove language support** - Maintain de/en at minimum
❌ **Don't break the API** - `reset()` and `trackingAllowed()` are public
❌ **Don't ignore the tests** - They exist for a reason
❌ **Don't modify cookie structure** - Server-side integrations depend on it
❌ **Don't change default cookie name** - Breaking change for existing users

### When Making Changes

1. **Read the existing code first** - Understand current patterns
2. **Check for similar functionality** - Don't duplicate code
3. **Test in multiple scenarios** - Plain HTML, Bootstrap, block mode
4. **Verify cookie behavior** - Test accept/reject/reset flow
5. **Update all documentation** - README.md, examples, this file
6. **Run existing tests** - Ensure nothing breaks
7. **Consider backward compatibility** - Many sites use this library

### Security Considerations

- **Cookie security**: Always use `SameSite=Strict` to prevent CSRF
- **XSS prevention**: Be careful with user-provided URLs (privacyPolicyUrl)
- **Content injection**: Validate any dynamic content in modal
- **No sensitive data**: Cookie only stores boolean consent status

### Browser Compatibility

Target: **Maximum browser compatibility**
- ES5 syntax ensures support back to IE9+
- No polyfills required
- Graceful degradation for edge cases

---

## Key Files Reference

### Production Files
- **`src/cookie-consent.js`** - Core library (161 lines) - Main implementation
- **`src/cookie-consent.css`** - Compiled styles - Use in production
- **`src/cookie-consent.scss`** - Style source - Edit for style changes

### Documentation
- **`README.md`** - User documentation - Primary reference for usage
- **`LICENSE`** - MIT License - Legal terms
- **`CLAUDE.md`** (this file) - AI assistant guide

### Testing & Examples
- **`test/Test.js`** - Test suite - Modify when adding features
- **`test/index.html`** - Test runner - Open in browser to run tests
- **`examples/*.html`** - Integration examples - Reference for usage patterns

### Configuration
- **`package.json`** - npm package config - Version, metadata, dependencies
- **`.gitignore`** - Git ignore rules - Don't commit node_modules, .idea, etc.

---

## Recent Changes (from git history)

- **1.4.12** - Current version
- **1.4.11** - Previous version
- **Tests with teevi** - Migration to teevi testing framework
- **Position fixes** - Multiple commits improving modal positioning
- **Documentation improvements** - Minor documentation updates

---

## External Resources

- **Demo**: https://shaack.com/projekte/cookie-consent-js/index.html
- **npm**: https://www.npmjs.com/package/cookie-consent-js
- **GitHub**: https://github.com/shaack/cookie-consent-js
- **Related Project**: https://github.com/shaack/bootstrap-cookie-consent-settings (more detailed settings, Bootstrap 4 required)

---

## Questions or Issues?

When working on this codebase:
1. Check README.md for user-facing documentation
2. Review existing tests for expected behavior
3. Look at examples for integration patterns
4. Maintain ES5 compatibility
5. Keep it simple and dependency-free

**Last Updated**: 2025-11-19
**For**: AI Assistants (Claude, etc.)
**Codebase Version**: 1.4.12
