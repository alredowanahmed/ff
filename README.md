<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1220,45:172554,100:2563EB&height=180&section=header&text=Team%20Grouping%20Dashboard&fontSize=36&fontColor=F8FAFC&fontAlignY=38&desc=Import%20Teams%20%7C%20Review%20Data%20%7C%20Build%20Groups&descAlignY=60&descSize=14" width="100%" alt="Team Grouping Dashboard" />
  <p><strong>Organize team registrations, review entries, and create groups with AI assistance.</strong></p>
  <p><a href="https://github.com/alredowanahmed/ff">Source</a></p>
  <p><img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react" alt="React" /> <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript" alt="TypeScript" /> <img src="https://img.shields.io/badge/Vite-Build-646CFF?style=flat-square&logo=vite" alt="Vite" /> <img src="https://img.shields.io/badge/AI-Gemini-4285F4?style=flat-square&logo=googlegemini" alt="Gemini" /></p>
</div>

## Overview

This project is a team-registration and group-organization dashboard. It presents team data in a structured table, supports importing a team list from a file, and provides AI-assisted name analysis and grouping workflows.

## Features

| Feature | Description |
|---|---|
| Team overview | Review team records in a structured table |
| File import | Import supported CSV or text files |
| Group display | View teams organized into groups |
| Sorting | Sort team information using table controls |
| AI-assisted review | Request team-name analysis through Gemini |
| Import feedback | See progress and success/error feedback |

## Technology

React 19 · TypeScript · Vite · Google Gemini SDK

## Local development

**Requirements:** Node.js 20+ recommended and npm.

```bash
git clone https://github.com/alredowanahmed/ff.git
cd ff
npm install
npm run dev
```

Configure the Gemini API key using the environment convention used by the app. Keep credentials in local environment files and out of Git. Run `npm run build` for a production build.

## Import guidance

Use the supported CSV or text format and check the import preview before proceeding. Remove unnecessary personal contact information from registration files, especially when sharing sample data or screenshots. AI analysis is advisory; organizers should review and approve final group assignments.

## Author

Created by **Protex** · [GitHub profile](https://github.com/alredowanahmed)
