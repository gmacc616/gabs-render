# gabs-render

Renders Remotion videos on free GitHub Actions machines, split across up to 20 runners in parallel.
Adapted from [coldframe](https://github.com/Razee4315/coldframe) (MIT, see `LICENSE.coldframe`).

This repo holds only the render workflow. Project files are read at run time from a private repo,
and every artifact (bundle, chunks, final MP4) is AES-256 encrypted before upload,
so the public artifacts are unreadable without the key.

## Secrets

| Secret | What |
|---|---|
| `SOURCE_SSH_KEY` | Private half of a read-only deploy key on the source repo |
| `RENDER_KEY` | Passphrase used to encrypt artifacts |

## Run

Actions → **render** → Run workflow, or:

```
gh workflow run render.yml -R gmacc616/gabs-render -f project=<folder> -f composition=<id> -f chunks=8
```

Download the `video` artifact and decrypt:

```
openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -pass file:<keyfile> -in <name>.mp4.enc -out <name>.mp4
```

Run inputs and logs are public: keep script text and other content out of them
(no input props; the composition reads its data from files in the project).
