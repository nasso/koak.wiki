# LLVM setup guide

Installing the right version of LLVM on your machine might be quite challenging. This wiki page attempts to list the common issues encountered on various platforms and how to resolve them.

## Debian/Ubuntu

```sh
sudo apt-get install llvm-9-dev
```

The previous command will install tools as `llvm-*-9` (e.g. `llvm-config-9`). If you want to have them available under `llvm-*` instead (**not necessary**), you can use `update-alternatives`:

```sh
sudo update-alternatives \
  --install /usr/bin/llvm-config       llvm-config      /usr/bin/llvm-config-9 100 \
  --slave   /usr/bin/llvm-ar           llvm-ar          /usr/bin/llvm-ar-9 \
  --slave   /usr/bin/llvm-as           llvm-as          /usr/bin/llvm-as-9 \
  --slave   /usr/bin/llvm-bcanalyzer   llvm-bcanalyzer  /usr/bin/llvm-bcanalyzer-9 \
  --slave   /usr/bin/llvm-cov          llvm-cov         /usr/bin/llvm-cov-9 \
  --slave   /usr/bin/llvm-diff         llvm-diff        /usr/bin/llvm-diff-9 \
  --slave   /usr/bin/llvm-dis          llvm-dis         /usr/bin/llvm-dis-9 \
  --slave   /usr/bin/llvm-dwarfdump    llvm-dwarfdump   /usr/bin/llvm-dwarfdump-9 \
  --slave   /usr/bin/llvm-extract      llvm-extract     /usr/bin/llvm-extract-9 \
  --slave   /usr/bin/llvm-link         llvm-link        /usr/bin/llvm-link-9 \
  --slave   /usr/bin/llvm-mc           llvm-mc          /usr/bin/llvm-mc-9 \
  --slave   /usr/bin/llvm-nm           llvm-nm          /usr/bin/llvm-nm-9 \
  --slave   /usr/bin/llvm-objdump      llvm-objdump     /usr/bin/llvm-objdump-9 \
  --slave   /usr/bin/llvm-ranlib       llvm-ranlib      /usr/bin/llvm-ranlib-9 \
  --slave   /usr/bin/llvm-readobj      llvm-readobj     /usr/bin/llvm-readobj-9 \
  --slave   /usr/bin/llvm-rtdyld       llvm-rtdyld      /usr/bin/llvm-rtdyld-9 \
  --slave   /usr/bin/llvm-size         llvm-size        /usr/bin/llvm-size-9 \
  --slave   /usr/bin/llvm-stress       llvm-stress      /usr/bin/llvm-stress-9 \
  --slave   /usr/bin/llvm-symbolizer   llvm-symbolizer  /usr/bin/llvm-symbolizer-9 \
  --slave   /usr/bin/llvm-tblgen       llvm-tblgen      /usr/bin/llvm-tblgen-9
```

## Windows

don't even think about it.

## Other platforms

If your platform isn't listed above, try to follow the [official guide](https://releases.llvm.org/9.0.0/docs/GettingStarted.html). If you had anything special to do to get it to work, please document it here!