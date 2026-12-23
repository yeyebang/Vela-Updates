WORK=$(mktemp -d /tmp/vela-updates-readme.XXXXXX) && \
git clone https://github.com/yeyebang/Vela-Updates.git "$WORK" && \
pbpaste > "$WORK/README.md" && \
git -C "$WORK" add README.md && \
git -C "$WORK" commit -m "docs: polish public release channel README" && \
git -C "$WORK" push origin main && \
rm -rf "$WORK"
