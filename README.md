# Neko Atsume 2 Wiki

Source for the [Neko Atsume 2 Wiki](https://github.com/eterNEETy/na2/wiki).

- `wiki/`: the wiki pages. A GitHub Action (`.github/workflows/sync-wiki.yml`) copies this
  folder into the wiki on every push to `main`, so fixes go here as pull requests,
  not through the wiki's edit button.
- `assets/`: images used by the wiki, named after the English in-game names
  (`assets/cats/`, `assets/mementos/`, `assets/goodies/`).

Game data comes from [NekoDB](https://nekodb.moe).
Neko Atsume 2 and all of its images and text are © Hit-Point Co., Ltd. This is an unofficial fan project.
