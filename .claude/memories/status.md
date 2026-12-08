# Status

- Moved from Vue CLI 5 + Vue 2 + bootstrap-vue to **Vite 8 + Vue 3.5 + Bootstrap 5.3 + bootstrap-vue-next** on
  2026-11-27 (PR #10), which cleared 137 alerts. Router 4 in hash mode (URLs still `#/...`), Vuex 4.
- `npm run serve` is Vite on :8080; the build still goes to `dist/`. Needs Node 20.19+ or 22.12+.
- **Not verified:** token refresh, real 401s, password reset and first login were only read, never run against the
  Laravel back end. Test those before relying on them.
- 0 open alerts on 2026-11-28. Dependabot status across all of the owner's repos is kept in `miesaf/dimensikini-laravel`, `.claude/memories/github-repos.md`.
