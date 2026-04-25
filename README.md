# Student ID Checker

Student ID Checker is a CSE446 Solidity project with a simple production website. It demonstrates a checkpoint-by-checkpoint learning path for checking student IDs, mapping student names, storing semester data, and running the final ID verification rule.

## Live Website

Live deployment: [student-id-checker.vercel.app](https://student-id-checker.vercel.app)

The website includes:

- A short project landing page.
- A GitHub repository link.
- A Solidity checkpoint timeline.
- A browser demo that mirrors the final `IDChecker` contract rule.

Repository: [github.com/Yuvraajrahman/CSE446](https://github.com/Yuvraajrahman/CSE446)

## Project Files

| File | Purpose |
| --- | --- |
| `checkpoint1.sol` | Checks an input student ID against one stored ID. |
| `checkpoint2.sol` | Stores and retrieves student names using a mapping. |
| `checkpoint3.sol` | Stores semester records using structs and arrays. |
| `Final project submission.sol` | Final rule-based student ID checker contract. |
| `index.html` | Static website markup. |
| `styles.css` | Website styling. |
| `script.js` | Interactive browser demo for the final ID rule. |
| `vercel.json` | Vercel deployment configuration. |

## Final Solidity Contract

The final submission contract stores a student name and exposes a `checkID` function. It extracts the last two digits of the submitted ID, then returns the stored name when the full ID is divisible by those last two digits. If the rule fails, it returns `Not found`.

## Run Locally

Validate the static website files:

```bash
npm run build
```

Start a local static server:

```bash
npm start
```

## Deploy With Vercel CLI

```bash
npx vercel --prod
```

The included `vercel.json` tells Vercel to run the static build check and serve the project root as the output directory.

## Author

Md. Tasnim Kabir