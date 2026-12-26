# miulabapp.com

Source of <https://miulabapp.com>, the MiuLab website. It is plain HTML and CSS with no build step, published with GitHub Pages from the root of `main`.

| Path | Page |
| --- | --- |
| `index.html` | Home |
| `tobe10/`, `tobe10/privacy/` | ToBe10 and its privacy policy |
| `boki3/`, `boki3/privacy/` | 簿記3級ドリル and its privacy policy |

## Preview

```sh
python3 -m http.server
```

Then open <http://localhost:8000>.

## Notes

- Pages are in English. Privacy policies are in English and Japanese; change both together.
- Do not delete the `CNAME` file. GitHub creates it when the custom domain is saved.
- The font is IBM Plex Mono, under the SIL Open Font License (`assets/ibm-plex-mono-LICENSE.txt`).
