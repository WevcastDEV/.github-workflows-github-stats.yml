# .github-workflows-github-stats.yml
ymls
name: Generate GitHub Profile Stats

on:
schedule:
- cron: "0 */12 * * *"

workflow_dispatch:

permissions:
contents: write

jobs:
generate-stats:
runs-on: ubuntu-latest

```
steps:

  - name: Checkout
    uses: actions/checkout@v4

  - name: Create stats directory
    run: mkdir -p stats

  - name: Generate GitHub Stats
    uses: anuraghazra/github-readme-stats@master
    with:
      username: WevertonCastelo
      output: stats/github-stats.svg
      theme: tokyo-night
      show_icons: true
      include_all_commits: true

  - name: Generate Top Languages
    uses: anuraghazra/github-readme-stats@master
    with:
      username: WevertonCastelo
      output: stats/top-languages.svg
      theme: tokyo-night
      layout: compact
      langs_count: 8

  - name: Commit generated statistics
    run: |
      git config --global user.name "github-actions[bot]"
      git config --global user.email "41898282+github-actions[bot]@users.noreply.github.com"

      git add stats/

      git diff --cached --quiet || git commit -m "chore: update GitHub profile statistics"

      git push
```
