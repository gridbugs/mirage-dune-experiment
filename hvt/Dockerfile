FROM archlinux

RUN pacman -Syu --noconfirm
RUN pacman -S --noconfirm ocaml gcc pkgconf sudo ripgrep git neovim tmux htop curl zip which sudo
RUN useradd --create-home --shell /usr/sbin/bash --gid users --groups wheel user
RUN echo '%wheel ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers


USER user
WORKDIR /home/user

RUN rm -f .bashrc .profile && \
  git clone --depth=1 https://github.com/gridbugs/dotfiles .dotfiles && \
  .dotfiles/install.sh

# Install all the neovim plugins specified in the dotfiles repo
RUN nvim -c qa

RUN sudo pacman -S --noconfirm make unzip

RUN curl -4fsSL https://github.com/ocaml-dune/dune-bin-install/releases/download/v3/install.sh | sudo sh -s 3.21.0 --install-root /usr --no-update-shell-config

RUN curl -fsSL https://opam.ocaml.org/install.sh > install_opam.sh && yes '' | sh install_opam.sh
RUN opam init --disable-sandbox --auto-setup
RUN opam install -y ocaml-solo5

COPY project project
RUN sudo chown -R user project
WORKDIR project
RUN dune pkg lock

#ENV PATH=/home/user/.opam/default/lib/ocaml-solo5/bin:/home/user/.opam/default/bin:$PATH
ENV PATH=/home/user/.opam/default/bin:$PATH

COPY build.sh .
RUN sudo chown user build.sh
