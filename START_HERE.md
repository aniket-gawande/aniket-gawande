# Install your new GitHub profile

Your special profile repository already exists and was publicly visible as empty on December 27, 2026:
https://github.com/aniket-gawande/aniket-gawande

## Before publishing

Review the README's achievements and role descriptions against your certificates and resume, and confirm the LinkedIn and LeetCode links. The resume supplied these facts; external award results were not independently verified. The profile intentionally omits your phone number, private contact details, and financial information.

## Option A — GitHub website (no terminal)

1. Extract this ZIP.
2. Sign in to GitHub and open the special profile repository above.
3. In the empty repository quick setup, choose **upload an existing file** (or Add file → Upload files if the repository is initialized).
4. Drag the extracted README.md and the entire assets folder into the upload page. Confirm it lists README.md and assets/profile-banner.png at those exact paths, not within an extra parent directory.
5. Commit with message: `Create recruiter-focused GitHub profile`.
6. Visit https://github.com/aniket-gawande and verify the banner and links render. Enable the profile README if prompted.

Do not upload this START_HERE.md guide unless you want it in your profile repository.

## Option B — Git from PowerShell

Clone the profile repository from a folder of your choice. Copy README.md and the assets folder from the extracted archive into the cloned folder, then:

```powershell
git clone https://github.com/aniket-gawande/aniket-gawande.git
cd aniket-gawande
# Copy the supplied README.md and assets folder into this directory.
git add README.md assets/profile-banner.png
git commit -m "Create recruiter-focused GitHub profile"
git branch -M main
git push -u origin main
```

If the repository is no longer empty, use its actual default branch and do not overwrite any changes blindly; review the local diff first.

## Profile sidebar — recommended

- Display name: Aniket Ashokrao Gawande
- Bio: IT '28 | Backend, Cloud & Applied AI | International Hackathon Finalist | Building practical, cloud-deployed software
- Location: Pune, India (optional)
- Website: https://mahafort-guide.pages.dev/
- Social link: https://www.linkedin.com/in/aniket-gawande25/

## Pins — order that tells a story

1. MAHAFORT-GUIDE
2. Arohan-amazon-ml-challenge-2026
3. Modular-Data-Visualiser
4. COVID-19-DATA-PREDICTION-AND-ANALYSIS
5. Razorpay-AI_REVENUE_RECOVERY (after improving its README)
6. DAA-Laboratory-Assignment- (after adding categorized problems and complexity notes), or another well-documented original project.

Unpin the profile config repository; the README already occupies the top of the profile.

## Project descriptions to update

| Repository | Recommended About description |
| --- | --- |
| MAHAFORT-GUIDE | AI-powered heritage tourism and offline trekking PWA with RAG, GPS trails, explainable risk intelligence, and automated cloud deployment. |
| Arohan-amazon-ml-challenge-2026 | Python business entity resolution pipeline with documented experiments and reproducible challenge submission. |
| Modular-Data-Visualiser | Modular Java Swing CSV visualization tool with chart recommendations, data aggregation and PNG export. |
| COVID-19-DATA-PREDICTION-AND-ANALYSIS | Interactive Python dashboard for state- and district-level COVID-19 trends and forecasting experiments. |
| Razorpay-AI_REVENUE_RECOVERY | TypeScript and Prisma buildathon prototype exploring AI-assisted revenue recovery. |

## Next improvements

- Add a short overview, architecture, screenshots and reproducible setup to every pinned repo.
- For MahaFort, keep the live frontend and backend reachable, and link genuine successful CI/CD runs.
- For the Amazon challenge, add a clear pipeline diagram, dataset instructions and actual evaluation results (not fabricated rankings).
- Add tests where they demonstrate important behavior; report actual coverage only.
- Distinguish team work, forks and personal contributions; never label a fork as your own original project.
- Keep course exercises in a clearly organized DSA repository; avoid deleting projects just to reduce the count.
- Review the README quarterly; update role and availability when they change.

## Verification

The README uses GitHub-compatible Markdown and HTML, an included local PNG banner, and ordinary links. It requires no credentials, paid service, external stats widget or automated workflow. It was prepared offline and has not been committed to GitHub.
