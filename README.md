# Guava's Glorious Game Gam

Site for my Guava-flavoured Game Jam that I host for my friends.

A Game Gam is *slightly* different than a normal Game Jam that you may have heard of before. Game Gams are super
friendly, forgiving, accessible, and have no winners, prizes, or rankings of any kind. Most importantly, they have far
more relaxed rules and timelines than Game Jams since their participants are not in the games industry and have their
own personal lives and jobs that they do not wish to put on hold for the duration of the event.

## Local Development

The site is built with [Hyde](https://github.com/poole/hyde) (v3 branch) and [GitHub Pages](https://docs.github.com/en/pages).

### Install Required Software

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

To build and serve the site locally, in order to test changes before pushing/merging, run this:

```bash
bundle exec jekyll serve --livereload
```

