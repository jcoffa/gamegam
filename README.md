# Guava's Glorious Game Gam

Site for my Guava-flavoured Game Jam of Glorious proportions that I host for my friends.

A Game Gam is *slightly* different than a normal Game Jam that you may have heard of before. Game Gams are super
friendly, forgiving, accessible, and have no winners, prizes, or rankings of any kind. Most importantly, they have far
more relaxed rules and timelines than Game Jams since their participants are not in the games industry and have their
own personal lives and jobs that they do not wish to put on hold for the duration of the event.

## Local Development

The site is built with [Jekyll](https://jekyllrb.com/)
using the [Hyde](https://github.com/poole/hyde) theme ([the updated v3 branch](https://github.com/poole/hyde/tree/v3))
and deployed via [GitHub Pages](https://docs.github.com/en/pages).

### Install Required Software

> [!NOTE]
> Only needed for local development; GitHub Pages automatically handles all required software for the deploy whenever
> the default remote branch receives a new commit.

On Arch Linux:

```bash
sudo pacman -S ruby rubygems ruby-bundler base-devel
```

On Ubuntu:

```bash
sudo apt install ruby-full ruby-bundler build-essential zlib1g-dev
```

Then install the ruby packages:

```bash
bundle config set --local path vendor/bundle
bundle install
```

### Serving Locally

To build and serve the site locally, in order to test changes before pushing/merging, simply run the `serve.sh` script.

Note that this is pre-configured to show drafts so that you can preview your draft posts before publishing them.
Remember to move a draft out of `_drafts` and into `_posts` once it's ready to hit production.

