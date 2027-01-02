name: Build Tailwind CSS

on:
  push:
    branches:
      - master
    paths:
      - 'index.html'
      - 'input.css'
      - '.github/workflows/tailwind.yml'
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Ensure input.css exists
        run: |
          if [ ! -f input.css ]; then
            printf "@tailwind base;\n@tailwind components;\n@tailwind utilities;\n" > input.css
          fi

      - name: Build minified output.css
        run: npx tailwindcss@3 -i input.css -o output.css --minify --content "./index.html"

      - name: Commit output.css if changed
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add output.css
          if ! git diff --cached --quiet; then
            git commit -m "chore: rebuild Tailwind output.css"
            git push
          else
            echo "output.css is already up to date."
          fi