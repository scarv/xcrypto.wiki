- [`${REPO_HOME}/src/docker`](./src/docker)
  contains material related to a
  [Docker](https://www.docker.com/)-based,
  XCrypto
  [container](https://cloud.docker.com/u/scarv/repository/docker/scarv/xcrypto).
  It supports containerised use of `make`, within an environment
  where the XCrypto toolchain
  (e.g., XCrypto-enabled `riscv32-unknown-elf-gcc` and `spike`)
  are pre-installed; doing so offers a way to quickly experiment
  with XCrypto in simulation *without* installing the toolchain,
  but clearly may not be suitable for use-cases beyond that.

  - An example of this approach is supplied in
    [`${REPO_HOME}/src/helloworld`](./src/helloworld),
    which relates to a simple
    ["hello world"](https://en.wikipedia.org/wiki/"Hello,_World!"_program)
    program; the associated build system is in
    [`${REPO_HOME}/src/helloworld/Makefile`](./src/helloworld/Makefile).

  - The idea is that for any target `X` in the `Makefile`, one
    can also use `X-docker`.  For example, executing

    ```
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

    ```
    make all
    ```

    except using the containerised toolchain.
