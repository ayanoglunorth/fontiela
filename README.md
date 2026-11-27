<div align="center">
  <img src="fontiela.svg" alt="Fontiela logo" width="80" height="80">

  # Fontiela

  **Preview the fonts installed on your PC as film title cards, before you commit one to a timeline.**
</div>

Fontiela is a local font catalog for Windows. It reads the fonts installed for your user account and sets them in 2.39:1 title cards, so you judge a typeface by how it looks as a studio name, a film title, a credit line or a subtitle, not as a pangram in a list.

Each card also carries a Turkish glyph test line. If `ğ`, `ş` or `İ` fall back to another font, you see it immediately and can drop that font from the shortlist. The interface is in Turkish.

## Run it

You need Windows 10 or 11, Python 3.10 or newer, and Chrome or Edge. There is nothing to install: it uses only the Python standard library.

1. Download the repository and extract it.
2. Double-click `fontiela.cmd`, or run `python app.py`.
3. It opens in your browser at `127.0.0.1`.

If Windows cannot find Python, install it and make sure `pythonw.exe` is on your `PATH`.

## Using it

The **Fontlarım** catalog lists your installed fonts. Search by family, style or file name, pick a face on a card, and use the weight slider when a font is variable. Install another font, then press **Yeniden tara** to rescan.

Four fields set the studio name, film title, credit name and subtitle across all cards. They are saved in your browser, and **Varsayılana dön** restores the sample text. A curated set of type treatments covers studio names, titles, credits and subtitles, and includes an example workflow for recreating a look in Premiere Pro. Menu names there may differ between Premiere versions.

## How it works

`app.py` reads the current user's font registry entries and font folder, and serves the catalog plus the font files inside that folder to a page on `127.0.0.1`. It never scans fonts installed for other users. It accepts `.ttf`, `.otf` and `.ttc`, and skips unreadable files and anything over 32 MB.

The server tries ports 8765 to 8775 and uses the first free one. Closing the tab does not stop it; end the Python process when you are done.

## Privacy and licences

Your font files stay on your machine. The curated previews load stylesheets and fonts from Google Fonts, so that part of the page needs a connection, and its download links open Google Fonts.

The MIT licence covers this code only. Fonts you have installed or downloaded keep their own licences, so check each one before using it in published work.

## Development

```powershell
python -m unittest -v test_app.py
```

The interface is `index.html`; the server and font scanner are `app.py`.

## License

[MIT](LICENSE)
