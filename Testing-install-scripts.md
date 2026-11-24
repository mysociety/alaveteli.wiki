These steps use [OrbStack](https://orbstack.dev) on a Mac. OrbStack runs
Linux VMs ("machines") on your Mac. It also shares your Mac's files with each
VM, at the same paths. So a VM can read `/Users/<you>/...` directly.

Each step says where to run its commands:

* **Mac**: a terminal on your Mac.
* **VM**: a shell inside the OrbStack machine.

## Install with a script

The script below does all the steps on this page for you. Save it on your
Mac as `orb-install-alaveteli.sh`, and make it executable. **Mac**:

```sh
chmod +x orb-install-alaveteli.sh
./orb-install-alaveteli.sh -h
```

**Mac**: install the release branch from your local repository, with a
theme, on Debian 13:

```sh
./orb-install-alaveteli.sh -o trixie \
  -r ~/path/to/alaveteli -b release/0.47.0.0 \
  -t ~/path/to/alavetelitheme
```

**Mac**: install `develop` from GitHub on Ubuntu 24.04, in a new VM:

```sh
./orb-install-alaveteli.sh -o noble -b develop -f
```

**Mac**: make a development install of your checkout on Debian 12:

```sh
./orb-install-alaveteli.sh -o bookworm -d -r ~/path/to/alaveteli
```

For a theme, the last part of the path must be the theme name, for example
`.../alavetelitheme`. Alaveteli names the theme after it.

**Mac**: install with the WhatDoTheyKnow theme at a given commit. Use `-c` to
set any `config/general.yml` setting the theme needs. This theme needs
`DONATION_URL`, because the install sets it to `null`:

```sh
./orb-install-alaveteli.sh -o bookworm -b release/0.47.0.0 \
  -r ~/path/to/alaveteli \
  -t ~/path/to/whatdotheyknow-theme -T 87145362 \
  -c DONATION_URL=https://www.mysociety.org/donate/
```

The sections after this one give the same steps by hand.

<details>
<summary><code>orb-install-alaveteli.sh</code></summary>

```bash
#!/usr/bin/env bash
#
# Install Alaveteli in an OrbStack VM, from a local repository or GitHub.
# Run this on your Mac. It never pushes anything.
#
# Usage:
#   orb-install-alaveteli.sh -o OS [options]
#
# Options:
#   -o OS        bookworm, trixie, jammy, noble or resolute, or any OrbStack
#                image as DISTRO:RELEASE, e.g. ubuntu:resolute (required)
#   -d           development install: use the checkout in -r in place,
#                with no clone. Default: production install
#   -r REPO      production: repository to clone, a local path or a URL
#                (default: https://github.com/mysociety/alaveteli.git).
#                Development: the checkout to use, required. It must be in a
#                directory named alaveteli and have a .git directory, so a
#                git worktree does not work
#   -b BRANCH    production only: branch or tag to install (default: master)
#   -t THEME     theme to install: a local path or a URL. The last part of
#                the path must be the theme name, e.g. .../alavetelitheme
#   -T REF       theme ref to check out: a branch, tag or commit. Default:
#                none, so Alaveteli picks the use-with-alaveteli-<version>
#                tag, or HEAD. A later rails-post-deploy resets the theme
#                to that choice
#   -c KEY=VALUE set a config/general.yml setting after the install. Give
#                it more than once for more settings. VALUE is quoted,
#                except true, false, null and numbers
#   -s SCRIPT    install-site.sh to use: a local path or a URL
#                (default: commonlib master on GitHub)
#   -n NAME      VM name (default: alaveteli-OS)
#   -f           delete the VM first, if it exists, for a clean install
#
# Examples:
#   orb-install-alaveteli.sh -o trixie \
#     -r ~/Developer/work/alaveteli/app -b release/0.47.0.0 \
#     -t ~/Developer/work/alaveteli/alaveteli-themes/alavetelitheme
#
#   orb-install-alaveteli.sh -o bookworm -b release/0.47.0.0 \
#     -t ~/src/whatdotheyknow-theme -T 87145362 \
#     -c DONATION_URL=https://www.mysociety.org/donate/
#
#   orb-install-alaveteli.sh -o noble -b develop -f
#
#   orb-install-alaveteli.sh -o bookworm -d -r ~/src/alaveteli

set -euo pipefail

# Bash reads a script while it runs. The braces make it read all of it
# first, so editing or copying the file during a run cannot break the run.
{

REPO=
BRANCH=
THEME=
THEME_REF=
SCRIPT=https://raw.githubusercontent.com/mysociety/commonlib/master/bin/install-site.sh
NAME=
OS=
DEV=false
FRESH=false
CONFIG=()

usage() { sed -n '2,/^$/s/^# \{0,1\}//p' "$0"; exit 1; }
fail() { echo "Error: $*" >&2; exit 1; }

while getopts 'o:dr:b:t:T:c:s:n:fh' opt; do
  case "$opt" in
    o) OS=$OPTARG ;;
    d) DEV=true ;;
    r) REPO=$OPTARG ;;
    b) BRANCH=$OPTARG ;;
    t) THEME=$OPTARG ;;
    T) THEME_REF=$OPTARG ;;
    c) [[ "$OPTARG" == ?*=* ]] || fail "-c needs KEY=VALUE, not $OPTARG"
       CONFIG+=("$OPTARG") ;;
    s) SCRIPT=$OPTARG ;;
    n) NAME=$OPTARG ;;
    f) FRESH=true ;;
    *) usage ;;
  esac
done

case "$OS" in
  bookworm|trixie) IMAGE="debian:$OS" ;;
  jammy|noble|resolute) IMAGE="ubuntu:$OS" ;;
  ?*:?*) IMAGE=$OS; OS=${OS#*:} ;;
  *) usage ;;
esac

# Local paths must be absolute, because the VM sees Mac files at the same
# paths.
abs() {
  case "$1" in
    *://*|git@*) echo "$1" ;;
    *) (cd "$1" && pwd) || fail "no such directory: $1" ;;
  esac
}

if [ "$DEV" = true ]; then
  [ -n "$REPO" ] || fail "-d needs -r with the path of your checkout"
  [ -z "$BRANCH" ] || fail "-b does not work with -d; check out the branch"
  REPO=$(abs "$REPO")
  [ "$(basename "$REPO")" = alaveteli ] ||
    fail "$REPO must be in a directory named alaveteli"
  [ -d "$REPO/.git" ] ||
    fail "$REPO/.git is not a directory (a worktree does not work)"
  SITE_DIR=$REPO
else
  REPO=$(abs "${REPO:-https://github.com/mysociety/alaveteli.git}")
  BRANCH=${BRANCH:-master}
fi
[ -n "$THEME" ] && THEME=$(abs "$THEME")

NAME=${NAME:-alaveteli-$OS}
HOST="$NAME.orb.local"
[ "$DEV" = true ] || SITE_DIR="/var/www/$HOST/alaveteli"

vm() { orb -m "$NAME" "$@"; }
site() { vm sudo -iu alaveteli bash -lc "cd '$SITE_DIR' && $1"; }
exists() { orb list | awk '{print $1}' | grep -qx "$NAME"; }

if exists && [ "$FRESH" = true ]; then
  echo "==> Deleting VM $NAME"
  orb delete -f "$NAME"
fi
if exists; then
  echo "==> Using existing VM $NAME (use -f for a clean install)"
else
  echo "==> Creating VM $NAME from $IMAGE"
  orb create "$IMAGE" "$NAME"
fi

echo "==> Installing base packages"
vm sudo apt-get update -qq
vm sudo apt-get install -y -qq rsyslog curl git

echo "==> Getting install-site.sh from $SCRIPT"
case "$SCRIPT" in
  *://*) vm curl -fsSL "$SCRIPT" -o /tmp/install-site.sh ;;
  *) vm cp "$(abs "$(dirname "$SCRIPT")")/$(basename "$SCRIPT")" /tmp/install-site.sh ;;
esac

if [ "$DEV" = true ]; then
  echo "==> Development install from $REPO"
  vm bash -c "cd '$(dirname "$REPO")' &&
    sudo sh /tmp/install-site.sh --dev alaveteli alaveteli '$HOST'"
else
  echo "==> Production install of $BRANCH from $REPO"
  vm sudo env REPOSITORY_URL_OVERRIDE="$REPO" BRANCH_OVERRIDE="$BRANCH" \
    sh /tmp/install-site.sh alaveteli alaveteli "$HOST"
fi

if [ ${#CONFIG[@]} -gt 0 ]; then
  echo "==> Setting ${CONFIG[*]} in config/general.yml"
  # Base64 keeps quotes and spaces in values away from the shell.
  b64=$(printf '%s\n' "${CONFIG[@]}" | base64 | tr -d '\n')
  site "CONFIG_B64='$b64' ruby -" <<'RUBY'
    file = 'config/general.yml'
    lines = File.readlines(file)
    ENV['CONFIG_B64'].unpack1('m').each_line(chomp: true) do |pair|
      key, value = pair.split('=', 2)
      unless value.match?(/\A(true|false|null|-?\d+(\.\d+)?)\z/)
        value = "'#{value.gsub("'", "''")}'"
      end
      line = "#{key}: #{value}\n"
      i = lines.index { |l| l.start_with?("#{key}:") }
      i ? lines[i] = line : lines << line
    end
    File.write(file, lines.join)
RUBY
fi

if [ -n "$THEME" ]; then
  echo "==> Setting theme $THEME in config/general.yml"
  # Change only the two settings, so the comments in the file stay.
  site "THEME='$THEME' ruby -" <<'RUBY'
    file = 'config/general.yml'
    lines = File.readlines(file)
    urls = ["THEME_URLS:\n", "  - '#{ENV['THEME']}'\n"]

    i = lines.index { |l| l.start_with?('THEME_URLS:') }
    if i
      j = i + 1
      j += 1 while lines[j]&.match?(/^\s+-/)
      lines[i...j] = urls
    else
      lines.concat(urls)
    end

    k = lines.index { |l| l.start_with?('THEME_BRANCH:') }
    k ? lines[k] = "THEME_BRANCH: false\n" : lines << "THEME_BRANCH: false\n"

    File.write(file, lines.join)
RUBY

  echo "==> Installing theme"
  if [ "$DEV" = true ]; then
    site "bin/rails themes:install"
  else
    site "script/rails-post-deploy"
  fi

  if [ -n "$THEME_REF" ]; then
    THEME_DIR="lib/themes/$(basename "$THEME" .git)"
    echo "==> Checking out $THEME_REF in $THEME_DIR"
    site "cd '$THEME_DIR' &&
      { git checkout --quiet --detach '$THEME_REF' 2>/dev/null ||
        git checkout --quiet --detach 'origin/$THEME_REF'; } &&
      git --no-pager log -1 --oneline"
    if [ "$DEV" != true ]; then
      echo "==> Building assets again"
      site "bundle exec rake assets:precompile assets:link_non_digest"
    fi
  fi
fi

if [ "$DEV" = true ]; then
  cat <<END

Development install done. Start the server in the VM:

  orb -m $NAME
  sudo -iu alaveteli
  cd $SITE_DIR
  RAILS_DEVELOPMENT_HOSTS=$HOST bin/rails s -b 0.0.0.0

Then open http://$HOST:3000/ on your Mac.
END
  exit 0
fi

echo "==> Starting Puma"
vm sudo systemctl restart alaveteli.puma

echo "==> Checking http://$HOST/"
sleep 5
code=$(curl -s -o /dev/null -w '%{http_code}' "http://$HOST/" || true)
echo "HTTP $code from http://$HOST/"
echo "Shell in the VM:  orb -m $NAME"
echo "Site directory:   $SITE_DIR"
[ "$code" = 200 ]
exit
}
```

</details>

## Set up a VM

**Mac**: make one VM for each supported OS:

```sh
orb create debian:bookworm alaveteli-bookworm
orb create debian:trixie alaveteli-trixie
orb create ubuntu:jammy alaveteli-jammy
orb create ubuntu:noble alaveteli-noble
```

Each VM is at `http://<machine>.orb.local/`, for example
`http://alaveteli-bookworm.orb.local/`.

## Open a shell in the VM

**Mac**: use one of these:

```sh
orb -m alaveteli-bookworm
```

```sh
ssh alaveteli-bookworm@orb
```

Both log you in as a user with the same name as your Mac user. That user can
use `sudo` without a password. Your prompt changes to the VM, for example
`you@alaveteli-bookworm:~$`. Type `exit` to go back to your Mac.

All the steps below that say **VM** start from this shell.

**VM**: install rsyslog and get the install script:

```sh
sudo apt-get install -y rsyslog
curl https://raw.githubusercontent.com/mysociety/commonlib/master/bin/install-site.sh -o ~/install-site.sh
```

## Production install

**VM**:

```sh
sudo sh ~/install-site.sh alaveteli alaveteli alaveteli-bookworm.orb.local
```

Wait for "Installation complete". Then, still in the **VM**, start Puma:

```sh
sudo systemctl start alaveteli.puma
```

**Mac**: open `http://alaveteli-bookworm.orb.local/` in a browser. There is
no SSL by default.

**VM**: to work on the site as the site user:

```sh
sudo -iu alaveteli
cd /var/www/alaveteli-bookworm.orb.local/alaveteli
```

## Test a branch that is not on GitHub

Use this to test a release branch, or install script changes, before you
push them. The install script clones from the URL in
`REPOSITORY_URL_OVERRIDE`, and checks out the branch in `BRANCH_OVERRIDE`. A
path on your Mac works as the URL, because the VM can read your Mac's files.
Nothing goes to GitHub.

**Mac**: commit the branch. The clone takes only committed work. Then find
the path of your checkout:

```sh
cd /Users/<you>/path/to/alaveteli
git log -1 --oneline release/0.47.0.0
pwd
```

The path can be the main checkout or a git worktree. In a worktree, `.git`
is a file that points to the main checkout, with an absolute path such as
`gitdir: /Users/<you>/path/to/alaveteli/.git/worktrees/<name>`. The VM sees
your Mac's files at the same paths, so git can follow it. All worktrees
share one repository, so every branch is there from any of these paths.

**VM**: open a shell in the VM (see above). Then run the install script with
the path from your Mac:

```sh
sudo REPOSITORY_URL_OVERRIDE=/Users/<you>/path/to/alaveteli \
  BRANCH_OVERRIDE=release/0.47.0.0 \
  sh ~/install-site.sh alaveteli alaveteli alaveteli-bookworm.orb.local
```

Submodules such as `commonlib` still come from their public URLs.

To test a branch that is on GitHub, give only `BRANCH_OVERRIDE`. **VM**:

```sh
sudo BRANCH_OVERRIDE=develop sh ~/install-site.sh alaveteli alaveteli alaveteli-bookworm.orb.local
```

## Development install

A development install uses an existing checkout. It does not clone. The
script uses `./<SITE-NAME>`, so the checkout must be in a directory named
`alaveteli`. If `./alaveteli` has no `.git` directory, the script clones a
new copy into it.

A git worktree does not work here. In a worktree, `.git` is a file, not a
directory, so the script does not find the checkout. Use the main checkout,
or make a full clone of the branch:

```sh
git clone --branch <branch> /Users/<you>/path/to/main-checkout alaveteli
```

**VM**: go to the directory on your Mac that holds the checkout, and run the
script:

```sh
cd /Users/<you>/path/to   # holds ./alaveteli
sudo sh ~/install-site.sh --dev alaveteli alaveteli alaveteli-bookworm.orb.local
```

**VM**: start the server as the site user:

```sh
sudo -iu alaveteli
cd /Users/<you>/path/to/alaveteli
RAILS_DEVELOPMENT_HOSTS=alaveteli-bookworm.orb.local bin/rails s -b 0.0.0.0
```

**Mac**: open `http://alaveteli-bookworm.orb.local:3000/` in a browser.
