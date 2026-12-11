# Frontend routes: app shell, data loading, and API consumption

This area defines the top-level application shell and the route components that orchestrate data fetching, authentication-aware rendering, and error mapping to the UI. It exists to compose the layout, manage nested routing with React Router, and delegate API calls to service/context layers while surfacing errors and navigation updates.

## Architecture

- Entry/layout: `frontend/src/App.jsx` defines the global layout (Navbar, Outlet, Footer). All routes render inside its `<Outlet />`.
- Route composition: Each route (e.g., `Home`, `Article`, `Profile`) renders its own layout and often a nested `<Outlet />` for child routes/tabs.
- Context-driven data and auth:
  - `useAuth` (from `../context/AuthContext`) supplies `isAuth` and, where needed, `headers` for authenticated API calls.
  - `FeedProvider` (from `../context/FeedContext`) scopes feed state and fetching to the home page routes.
- API access: Route components call service functions (e.g., `getArticle`) and pass auth headers when present. Errors are either surfaced to the user (login/signup) or mapped to navigation (article not found).

## frontend/src/App.jsx

Top-level application shell and routing outlet.

- Responsibility: Renders the global `<Navbar />` in `<header>`, `<Footer />` in `<footer>`, and a central `<Outlet />` where all route components mount.
- Control flow: React Router loads this component as the parent element; nested route elements render inside `<main><Outlet /></main>`.
- Side effects: None. Pure layout; does not fetch data or read auth state directly.
- Dependencies: `./components/Navbar`, `./components/Footer`, `react-router-dom` `Outlet`.

## frontend/src/routes/Home.jsx

Home page and feed scaffolding with optional marketing banner.

- Responsibility: Displays the Conduit banner for unauthenticated users, sets up `FeedProvider` for the feed UI, and renders `FeedToggler` with a nested `<Outlet />` where the active feed list route mounts. Also shows `PopularTags` alongside the feed.
- Auth-aware rendering: Uses `const { isAuth } = useAuth()` to decide whether to show the banner. Feed behavior may also depend on auth inside `FeedProvider`/children, but this component only gates the banner.
- Data flow:
  - Provides feed state via `<FeedProvider>` to its descendants (`FeedToggler`, nested feed lists, and `PopularTags`).
  - Nested routes render inside the left column via `<Outlet />`.
- Layout:
  - If not authenticated, renders `<BannerContainer>` with title "conduit" and tagline.
  - Wraps content in `<ContainerRow type="page">`, with two columns: a 9-column feed area and a sidebar with `<PopularTags />`.
- Dependencies: `useAuth`, `FeedProvider`, `FeedToggler`, `BannerContainer`, `ContainerRow`, `PopularTags`, `react-router-dom` `Outlet`.

## frontend/src/routes/Article/Article.jsx

Article detail route: loads and renders a single article, with buttons and tags, and supports nested sub-routes (e.g., comments or related views).

- Responsibility: Fetches article data by `slug` when not provided via navigation state, renders the article banner, body (as Markdown), tags, and action buttons in both the banner and actions section. Hosts a nested `<Outlet />` for child routes.
- Inputs:
  - Route param: `slug` from `useParams()`.
  - Optional navigation state: expects an article-like object passed through `useLocation().state`. If present, the component skips fetching and uses this preloaded data.
  - Auth headers: `headers` from `useAuth()` if available; passed to the `getArticle` service.
- Data loading:
  - Effect: On mount or when `[isAuth, slug, headers, state, navigate]` change, if `state` is falsy, invokes `getArticle({ slug, headers })`.
  - Success: `then(setArticle)` populates local state with the result.
  - Error handling: `catch` logs the error and redirects to `"/not-found"` via `navigate("/not-found", { replace: true })`.
- Rendering details:
  - Banner: `<BannerContainer>` contains `<h1>{title}</h1>` and `<ArticleMeta author={author} createdAt={createdAt}>` with `<ArticlesButtons article={article} setArticle={setArticle} />`.
  - Body: Renders `body` via `<Markdown options={{ forceBlock: true }}>{body}</Markdown>` when `body` is truthy.
  - Tags: `<ArticleTags tagList={tagList} />`.
  - Actions: Repeats `<ArticleMeta>` and `<ArticlesButtons>` in an `.article-actions` section.
  - Nested content: `<Outlet />` below actions for child routes.
- Side effects:
  - Navigation on fetch failure to `/not-found` (replace history).
  - Buttons likely mutate the article via `setArticle` (actual mutations live in `ArticlesButtons`).
- Dependencies: `useAuth` for `headers` and `isAuth`, `getArticle` service, `react-router-dom` `useParams`, `useLocation`, `useNavigate`, `Outlet`; UI components (`ArticleMeta`, `ArticlesButtons`, `ArticleTags`, `BannerContainer`); `markdown-to-jsx`.

## frontend/src/routes/Login.jsx

Login route: wraps the login form and surfaces backend errors.

- Responsibility: Hosts `<LoginForm />` inside `<AuthPageContainer />`. Collects error messages from the form via an `onError` callback and passes them to the container for display.
- Error flow:
  - Local state: `const [errorMessage, setErrorMessage] = useState();`
  - Callback: `handleError = (error) => { setErrorMessage(error); }`
  - Propagation: `<AuthPageContainer error={errorMessage} ...>` displays the current error.
- Layout and navigation aids: Passes `path="/register"`, `text="Need an account?"`, `title="Sign in"` to the container, enabling cross-link to sign-up.
- Dependencies: `AuthPageContainer`, `LoginForm`, React `useState`.

## frontend/src/routes/SignUp.jsx

Signup route: wraps the registration form and surfaces backend errors.

- Responsibility: Hosts `<SignUpForm />` inside `<AuthPageContainer />`. Mirrors the login flow for error capture and display.
- Error flow:
  - Local state: `const [errorMessage, setErrorMessage] = useState();`
  - Callback: `handleError = (error) => { setErrorMessage(error); }`
  - Propagation: `<AuthPageContainer error={errorMessage} ...>` displays the current error.
- Layout and navigation aids: Passes `path="/login"`, `text="Sign in to your account"`, `title="Sign up"` to the container, enabling cross-link to login.
- Dependencies: `AuthPageContainer`, `SignUpForm`, React `useState`.

## frontend/src/routes/Settings.jsx

Settings route: provides the user settings form in a centered column.

- Responsibility: Renders `<SettingsForm />` within a standard page layout via `<ContainerRow type="page">`.
- Rendering details: Wraps form in a `div` with classes `col-md-6 offset-md-3 col-xs-12`, and includes `<h1 className="text-xs-center">Your Settings</h1>`.
- Data/auth: This component itself does not enforce auth; the assumption is a higher-level guard or `SettingsForm` performs auth checks and API calls.
- Dependencies: `ContainerRow`, `SettingsForm`.

## frontend/src/routes/Profile/Profile.jsx

Profile route: renders author info and toggles between “My Articles” and “Favorited Articles” via nested routes.

- Responsibility: Displays user info header and a tabbed articles section. Hosts a nested `<Outlet />` where tab content (lists) render.
- Navigation state handoff: Retrieves `{ state } = useLocation()` and passes it through as `state` prop to both `<NavItem text="My Articles" url="" state={state} />` and `<NavItem text="Favorited Articles" url="favorites" state={state} />`. Child routes accessed via those nav items receive the same `state` for context or preloaded data.
- Layout:
  - Header: `.user-info` with `<ContainerRow>` and `<AuthorInfo />`.
  - Tabs: Inside a centered container, renders a `ul.nav.nav-pills.outline-active` with two `<NavItem>`s controlling nested routes.
  - Content: `<Outlet />` renders the selected tab’s articles list.
- Data/auth: This route does not itself fetch articles or enforce auth; nested routes or `NavItem` targets are expected to fetch based on profile/author context.
- Dependencies: `AuthorInfo`, `ContainerRow`, `NavItem`, `react-router-dom` `Outlet`, `useLocation`.

## API contracts and behaviors in use

While most API interactions are abstracted behind components and services, there is one explicit service usage in this area:

- getArticle service
  - Call site: `frontend/src/routes/Article/Article.jsx`
  - Invocation: `getArticle({ slug, headers })`
  - Inputs: `slug` from route params; `headers` from `useAuth()` (likely contains auth token when logged in).
  - Expected behavior: Returns an article object compatible with the component’s state shape (fields accessed: `title`, `body`, `tagList`, `createdAt`, `author`).
  - Error mapping: Any thrown/rejected error triggers a redirect to `/not-found`.

Other forms (`LoginForm`, `SignUpForm`, `SettingsForm`) handle their own API calls internally; they surface errors up via `onError` (login/signup) or are fully encapsulated (settings).

## Gotchas

- Navigation state vs. fetching in Article: If an article object is passed via router `state`, the `Article` route will not fetch. Ensure upstream navigations include fresh data or force a refetch (e.g., by not passing `state`) when necessary. Stale `state` means the page won’t update until a dependency changes.
- Auth headers dependency: The `Article` effect depends on `headers` and `isAuth`. Toggling auth state while viewing an article will re-run the effect only when `state` is falsy. If you rely on different article fields based on auth (e.g., favorited status), avoid navigating with `state` so the effect fetches with the correct headers.
- Error handling conventions:
  - Article load failures redirect to `/not-found` and replace history. If you change `getArticle` to return non-throwing error results, ensure the catch still executes on 404-like cases.
  - Login/SignUp forms must call `onError(error)` with a user-displayable string; otherwise errors won’t be visible in the container.
- Nested routing assumptions:
  - `Home` and `Profile` both rely on nested routes rendering into `<Outlet />`. Adding/removing child routes must keep the surrounding providers/layouts (`FeedProvider`, `ContainerRow`) intact, or children may lose required context.
- Markdown rendering: `Article` uses `markdown-to-jsx` with `{ forceBlock: true }`. Changes to this option will alter layout and could break styling expectations for inline vs. block elements.