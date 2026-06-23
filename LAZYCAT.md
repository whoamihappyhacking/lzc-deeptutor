# DeepTutor LPK packaging notes

This project is packaged as an LPK V2 app with:

- `package.yml` for app metadata and permissions.
- `lzc-manifest.yml` for runtime services and routing.
- `lzc-build.yml` for embedded image builds.

Build:

```bash
lzc-cli project build -o dist/deeptutor.lpk
```

Deploy for development:

```bash
lzc-cli project deploy
```

Runtime shape:

- `deeptutor`: the main all-in-one backend and frontend container.
- `sandbox-runner`: an internal sidecar used by `exec` and `code_execution`.

The app does not need Docker daemon access at runtime and should not mount a
Docker socket. The main container talks to `sandbox-runner` over HTTP via
`DEEPTUTOR_SANDBOX_RUNNER_URL`. Persistent state is stored under
`/lzcapp/var/data`, mounted at `/app/data` in the main container. The runner
only receives the workspace subtrees and does not receive settings or API keys.

Runtime tmpfs mounts are declared through `lzc-build.yml` `compose_override`,
not directly in `lzc-manifest.yml`, so `/var/run` can be mounted with
`mode=1777`. This is required because supervisord is started as the
unprivileged `deeptutor` user and writes `/var/run/supervisord.pid`.

The Lazycat file picker is integrated through browser-side
`application.injects`. The official chooser script is vendored at
`lzc-content/lazycat-injects/lzc-file-chooser-inject.js` and packaged through
`lzc-build.yml` `contentdir`, then loaded from
`file:///lzcapp/pkg/content/lazycat-injects/lzc-file-chooser-inject.js`. This
keeps the upstream DeepTutor frontend unchanged while intercepting native
`showOpenFilePicker()`, `showSaveFilePicker()`, and `<input type="file">`
flows. No `document.read` or `document.write` permission is requested for this:
those package permissions grant container-side document access, while this
integration uses the browser-side `/_lzc/files/home` chooser endpoint.

The LPK build uses `images.<alias>.builder: local` intentionally. With
`lzc-cli 2.0.8`, the default remote builder can finish both image builds and
then hang while SSH waits for the target box to run `pack-images
--manifest-only`. Local builder keeps the image packaging path on this machine
and avoids that remote manifest step.

DeepTutor needs outbound internet for model providers, search providers, GitHub,
arXiv, and optional model/skill hubs. If users want to connect to LAN model
servers such as Ollama or LM Studio, grant the optional `net.lan` permission and
configure provider base URLs in the web settings.
