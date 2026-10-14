# HealthPlatform

Monorepo parent for the HealthPlatform project. `App`, `Backend`, `Frontend` and
`WatchApp` are independent git repositories wired in as **git submodules**.

| Path       | Repository                                        |
| ---------- | ------------------------------------------------- |
| `App/`      | https://github.com/enzomtpYT/HealthPlatform-App      |
| `Backend/`  | https://github.com/enzomtpYT/HealthPlatform-Backend   |
| `Frontend/` | https://github.com/enzomtpYT/HealthPlatform-Frontend |
| `WatchApp/` | https://github.com/enzomtpYT/HealthPlatform-WatchApp |

## Clone

```sh
git clone --recurse-submodules https://github.com/enzomtpYT/HealthPlatform.git
```

Already cloned without submodules?

```sh
git submodule update --init --recursive
```

## Working with submodules

Commit inside the submodule first, then record the new pointer in the parent:

```sh
cd Backend
# ... make changes ...
git add -A && git commit -m "..." && git push
cd ..
git add Backend && git commit -m "chore: bump Backend pointer" && git push
```
