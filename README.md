<h1><img src="hero.svg" alt="Viet Nguyen" width="100%"></h1>

I'm a software engineer in Japan. I build VR and 360° video platforms, web apps and AI tools. Most of that work is private; this is what I build in the open.

## [i18n-hunter](https://github.com/tiepviet/i18n-hunter)

Finds the hardcoded strings in a Vue or React app, replaces them with i18n calls and adds the keys to your locale file.

```diff
- <h1>User Information</h1>
+ <h1>{t('src.lbl.user_information')}</h1>
- <button type="button">Cancel Operation</button>
+ <button type="button">{t('src.btn.cancel_operation')}</button>
```

It parses the AST instead of matching text, checks that the new code compiles before writing it, and can roll everything back. TypeScript, MIT.

## [stock-screener](https://github.com/tiepviet/stock-screener)

Screens, backtests and sends alerts for stocks on the Tokyo Stock Exchange. Python and Streamlit.

## Say hello

[LinkedIn](https://www.linkedin.com/in/tiepviet/) · [X](https://x.com/Vietnguyenq) · [Ko-fi](https://ko-fi.com/tiepviet)

Found a bug, or a string i18n-hunter missed? [Open an issue](https://github.com/tiepviet/i18n-hunter/issues).
