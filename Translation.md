This is how I translated this project to my language:

1. Fork this repository
2. Clone your fork to your computer using `git clone <yourGitHubName>/HeroicGamesLauncher` (in my case: BiRo96/HeroicGamesLauncher)
3. copy `public/locales/en` folder and rename it to your language's locale code, for exaple: `public/locales/hu`
4. in this folder you renamed, translate the files' content, below:
   - public/locales/hu/gamepage.json
   - public/locales/hu/login.json
   - public/locales/hu/translation.json
5. there is an array called `supportedLngs` in `electron/main.ts` and `src/index.tsx` and another array called `locales` in `i18next-parser.config.js`
   - put your language's locale code at the end of this array (in my case, it is `hu` /hungarian/)
6. to make your language selectable, put the language locale code and the name of your language **in your own language** in the array called `languageLabels` in `src/components/UI/LanguageSelector.tsx` (like this: `'es': 'Español',
    'hu': 'Magyar',` etc.)
7. and finally, put your language's english name in `README.md` at the bottom of the list under `## Language Support`
8. you made it!! 🥳  now you only have to get it to the origin project, so make a `git commit` and a `git push` and your changings are now in your own fork (in `<yourGitHubName>/HeroicGamesLauncher`)
9. if it's all ok, everything works, your changings are on github in forked project files, then you only have to make a [Pull Request](https://github.com/flavioislima/HeroicGamesLauncher/compare)
   - click on the text link `compare across forks` and select `head repository:<yourGitHubName>/HeroicGamesLauncher`, `compare: <yourBranchName>` on the right side of the `<-` arrow
   - click on `create pull request`, add an title for it like: `Adding <languageName>`
   - wait for someone with write access to review and accept your changes to get it merged into the original main project

🥳 YOUR DONE 🥳 
thanks for your help