# Law Student Motivation

My first website built with Copilot in GitHub Codespaces for the Goodwall challenge

by **Adekunle Hamsat** — #MyFirstWebsite

## About this project

This is my entry for the Goodwall challenge: *Build a simple website with Copilot and get one step closer to your GitHub certificate. Create something fun, like a website that shares random facts.*

My own idea is **Law Student Motivation**: click **Show me another** and the page shows a random motivational quote and a fun fact for law students. It is styled pink, brown and white in a single `index.html` file.

## How I built it

1. Opened Copilot in GitHub Codespaces for this repository.
2. Typed this prompt to Copilot:

   > Create an HTML page that shows a random motivational quote and fun fact for law students when I click a button, styled pink, brown and white, in index.html

   I also tried the challenge example prompt:

   > Create an HTML page that shows random fun facts

3. Copilot was not available for my account: in Codespaces it replied "Sorry, something went wrong.", and GitHub Copilot on the web said "You are not licensed to use Copilot." So I did not pay or upgrade; I created the same `index.html` manually following that prompt, and documented it here honestly.
4. Ran/previewed the page from Codespaces with a local preview server (Live Server equivalent):

   ```bash
   python3 -m http.server 8000
   ```

   Then opened the forwarded port 8000 preview in the browser and clicked **Show me another** to check a new quote and fun fact appeared.
5. Took a screenshot of it working to share on Goodwall using #MyFirstWebsite.

## Files

- `index.html` — the complete website (HTML, CSS and JavaScript in one file)
- `README.md` — this file
