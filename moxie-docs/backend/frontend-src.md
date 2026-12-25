# Form submission and backend error mapping

Login, SignUp, Settings, and in-article actions are the frontend surfaces in scope for backend error handling. The shared concern is how each surface turns a backend rejection into feedback that tells the user whether they can correct the input or are not permitted to complete the action.

## Architecture

The four surfaces are entry points for comparing error handling. The presence of similar behavior across them does not establish that they share a handler or a response format.

- Account forms: `frontend/src/Login.jsx` and `frontend/src/SignUp.jsx`.
- Settings form: `frontend/src/Settings.jsx`.
- Actions within an article: `frontend/src/Article/Article.jsx`.

The component implementations are not available in this source set, so request contracts, response fields and status codes, and the UI state used to display errors are not verified.

## `frontend/src/Login.jsx`

Login is the surface for sign-in submission feedback. When comparing it with SignUp, distinguish feedback that asks the user to correct an input from feedback that reports the sign-in attempt was rejected.

## `frontend/src/SignUp.jsx`

SignUp is the surface for registration submission feedback. Separate errors the user can address by editing a field from failures that apply to the registration attempt as a whole.

## `frontend/src/Settings.jsx`

Settings is the surface for settings submission feedback. Distinguish rejected input from a denied change: the former can call for an edit, while the latter should not suggest that editing the same value will grant permission.

## `frontend/src/Article/Article.jsx`

The article component is the surface for feedback on in-article actions. Evaluate error handling per action rather than treating every backend rejection as a form validation error. Feedback should identify which action failed and whether the user can do anything to resolve it.