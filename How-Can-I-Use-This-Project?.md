Good question!

First things first: are you comfortable with JSON files or JavaScript code?

[Yes!](#yes)

[No...](#no)

---

# Yes

> I am comfortable with JSON and / or JavaScript code.

Excellent. Clone / download the project, run

- `yarn`
- `yarn fake` :warning: do not skip this :warning:
- `yarn start`

Then:

- edit `src/data/data.json`
- save
- repeat

When you've got things as you like them, print the page from your browser. You should get a perfectly A4-sized PDF (or printout if you like), ready for sharing.

---

# No

OK. I'll take things one step at a time.

First of all, you need Node.js. You can find out how to install that [on their website](https://nodejs.org/en/).

Then, you need to install Yarn. You can find out about that [on their website](https://yarnpkg.com/getting-started).

Once you've got those two set up, you'll need a copy of this project. You can either download a zip (easier) or get a copy of the code (recommended). You only need to do one of these.

**To download a zip copy,** press the green download button on the repository page, and then press `Download ZIP`. Or you could click this link: [`Download web-resume .zip`](https://github.com/k4y4k/web-resume/archive/refs/heads/main.zip).

Extract that zip somewhere where you can find it again.

**To clone the repo,** you can run this line in your terminal (requires [Git](https://git-scm.com)):

```
git clone https://github.com/k4y4k/web-resume
```

or by using GitHub Desktop, or however you usually clone repos.

Once you have the code (either by downloading a zip copy **or** cloning the repo), go into its folder. You should be able to see a `package.json` file.

Open your terminal up in this location (or `cd` into the directory) and run

```
yarn
```

and then, when that's finished, run

```
yarn fake
```

and then, when that's finished, run

```
yarn start
```

`web-resume` should open in your browser.

To edit the contents of your resume, change `data.json` in `src/data/data.json` with your favourite text editor (like Visual Studio Code).

The webpage should auto-update. If it doesn't, you can always refresh it yourself.

Once you have things as you like them, you can print (`CTRL`+`P` on Windows / Linux, not sure on Mac) the page. If you select an option with PDF in the name, you'll have a nice PDF resume you can send to people :)