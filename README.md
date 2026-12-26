<div align="center">

![J'Accuse! - the cat is gone, the suspects are lying, you have five minutes](docs/banner.png)

# 🔍 J'ACCUSE!

### Zophie the Cat has been catnapped. Someone here is lying.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8)
![No build step](https://img.shields.io/badge/build-none-success)
![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey)

</div>

---

You are the world-famous detective **Mathilde Camus**. Nine suspects, nine places, nine very strange items, and **five minutes** on the clock. Three or four of the suspects are liars. You get **three accusations**. Choose wisely.

## 📸 Screenshots

| The case opens | Interrogation | Your notebook | The moment of truth |
|:---:|:---:|:---:|:---:|
| <img src="docs/title.png" width="200" alt="Title screen"> | <img src="docs/interrogation.png" width="200" alt="Questioning a suspect"> | <img src="docs/notebook.png" width="200" alt="Detective notebook"> | <img src="docs/accuse.png" width="200" alt="Accusation dialog"> |

## 🕵️ How to play

1. **Take a taxi** to any of the 9 locations.
2. **Meet the suspect** there and note the item beside them.
3. **Ask about** people and items you've already discovered, or **ask about Zophie**.
4. **Cross-check** the answers in your notebook. Liars *never* tell the truth.
5. **Shout J'ACCUSE!** at the culprit before time runs out.

> 💡 **Tip:** If a suspect's claim contradicts something you've seen with your own eyes, don't trust anything else they say.

## ✨ Features

- 🎲 A new mystery every game: suspects, items, places, liars and culprit are shuffled
- ⏱️ Five-minute countdown with a final-minute warning
- 📓 Notebook that records every clue for you
- 📱 Mobile-first, and installable as an app with offline support
- 🌧️ Noir atmosphere with animated rain and film grain
- 🪶 No frameworks, no dependencies to install, no build step

## 🚀 Run it locally

```bash
git clone https://github.com/YOUR-USERNAME/jaccuse.git
cd jaccuse
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## 🌐 Deploy

- **Netlify:** drag the folder onto Netlify, or connect the repository. Leave the build command empty.
- **GitHub Pages:** go to *Settings → Pages → Deploy from a branch → `main` / root*.

## 🗂️ Project structure

```
jaccuse/
├── index.html       # The whole game: markup, styles and logic
├── manifest.json    # PWA metadata
├── sw.js            # Service worker (offline support)
├── favicon.ico
├── icons/           # App icons
└── docs/            # README images
```

## 🙏 Credits

Based on **J'Accuse!** (Project #38) from [*The Big Book of Small Python Projects*](https://inventwithpython.com/bigbookpython/) by **Al Sweigart**. This is an unofficial web adaptation with a new touch-friendly interface.

## 📄 License.

[Creative Commons Attribution-NonCommercial-ShareAlike 4.0](LICENSE). Free to share and adapt with credit, for non-commercial use, under the same license.
