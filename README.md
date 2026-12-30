<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090014,50:301060,100:8A2BE2&height=220&section=header&text=VRUNDA%20VAGHASIYA&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Creative%20Developer%20%7C%20Tech%20Explorer&descAlignY=58&descSize=16" width="100%"/>

<br>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=19&duration=3000&pause=1000&color=B57AFF&center=true&vCenter=true&width=600&lines=Hello%2C+I'm+Vrunda+%F0%9F%91%8B;Computer+Engineering+Student;Exploring+Artificial+Intelligence;Learning+Python+%26+Web+Development;Building+My+Dreams+With+Code" />

</div>

---
<h2 align="center">🚀 FEATURED PROJECTS</h2>

<div align="center">

<table>
<tr>
<td width="50%" align="center">

### 📊 Data Analytics Dashboard

Exploring data visualization and interactive dashboards using Power BI.

**Status:** Learning & Building

</td>

<td width="50%" align="center">

### 🐍 Python Projects

Developing Python programs and improving problem-solving skills.

**Status:** In Progress

</td>
</tr>

<tr>
<td width="50%" align="center">

### 🌐 Web Development

Creating responsive and creative websites using HTML, CSS and JavaScript.

**Status:** Exploring

</td>

<td width="50%" align="center">

### 🤖 DivyaKatha AI

An AI-powered mythology storytelling project.

**Status:** In Development

</td>
</tr>
</table>

</div>

name: Generate 3D Contribution Graph

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Generate 3D Graph
        uses: yoshi389111/github-profile-3d-contrib@0.7.1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          USERNAME: ${{ github.repository_owner }}

      - name: Commit Graph
        run: |
          git config user.name github-actions
          git config user.email github-actions@github.com
          git add -A
          git commit -m "Generate 3D contribution graph" || exit 0
          git push
