# Contributing to GramOS

## Development Guidelines
1. Keep API routes versioned under `/api/v1/` in `server/src/routes/` and wrap async handlers with `asyncHandler`.
2. Protect authenticated endpoints with `verifyJWT` (`server/src/middlewares/auth.middleware.js`) and role routes with `ProtectedRoute` (`client/src/components/ProtectedRoute.jsx`).
3. Verify frontend linting and production builds before opening a pull request:
   ```bash
   cd client
   npm run lint
   npm run build
   ```
