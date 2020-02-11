- `${REPO_HOME}/src/docker`
  contains material related to a
  [Docker](https://www.docker.com/)-based,
  XCrypto
  [container](https://cloud.docker.com/u/scarv/repository/docker/scarv/xcrypto).
  It supports containerised use of `make`, by providing an environment
  in which the tool-chain
  (e.g., XCrypto-enabled `riscv32-unknown-elf-gcc` and `spike`)
  has been pre-built and installed;
  doing so allows experimentation with XCrypto, without the barrier to
  entry associated with building or installing the tool-chain yourself.

- An example of this approach is supplied in
  `${REPO_HOME}/src/helloworld`
  which relates to a simple
  ["hello world"](https://en.wikipedia.org/wiki/"Hello,_World!"_program)
  program; the associated build system is in
  `${REPO_HOME}/src/helloworld/Makefile`.

- The idea is that for any target `X` in the `Makefile`, one could also 
  use `X-docker`.  For example, executing

  ```sh
  make all-docker
  ```

  will

  - mount the current working directory, i.e.,
    `${REPO_HOME}/src/helloworld`
    as
    `/mnt/scarv/xcrypto`
    within the container,
    then
  - execute `make all` in
    `/mnt/scarv/xcrypto`
    within the container,
    as a user whose UID and GID match `${USER}`,

  and, as such, do the same as executing

  ```sh
  make all
  ```

  except using the containerised tool-chain.