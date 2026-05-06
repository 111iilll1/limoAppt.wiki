 # Download
curl -O https://raw.githubusercontent.com/franckferman/ubuntu-post-install/stable/ubuntu-post-install.sh

# Review before running (always a good idea)
less ubuntu-post-install.sh

# Run with defaults
bash ubuntu-post-install.sh

# Common desktop setup: dark theme, performance, devops tools
bash ubuntu-post-install.sh --theme dark --power-profile performance --extras devops,signal

# Privacy-focused machine
bash ubuntu-post-install.sh \
  --theme dark \
  --extras privacy \
  --firefox-profiles main \
  --firefox-hardened-profiles main

# Minimal install, steps 1-5 only
bash ubuntu-post-install.sh --apps-profile minimal --steps 1-5

---------------

