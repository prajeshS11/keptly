# Keptly with live AI, for Netlify

1. Log in at https://app.netlify.com. Open your site, go to Deploys, and drag this whole folder onto the drop area (or use https://app.netlify.com/drop while logged in).
2. In the site, open Site configuration, then Environment variables, and add:
   - OPENAI_API_KEY = your OpenAI key
   - ACCESS_CODES = invite codes you invent, comma-separated, e.g. ethglobal-7Kq2xP,judge-9fT4mW
   - optional: RATE_PER_HOUR = 10, DAILY_CAP = 200, AI_MODEL = gpt-4.1-mini
3. Drag the folder onto Deploys again, because new variables only apply to new deploys.
4. Test: open https://YOUR-SITE.netlify.app/.netlify/functions/draft in a browser. It should show {"error":"Use POST."}. Then open the site, type a code, and click Draft acceptance criteria.

Set a monthly spending limit in your OpenAI account. The in-app limits reset when the function restarts.
