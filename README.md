# Getting started with the openXC7 FPGA toolchain

This guide takes you from zero to a running design on a Xilinx Series 7
development board using only open-source tools. No Vivado, no licenses:

- [Yosys](https://github.com/YosysHQ/yosys) — RTL synthesis (`synth_xilinx`)
- [nextpnr](https://github.com/openXC7/nextpnr) — place and route
- [fpga-as](https://github.com/lromor/fpga-assembler) — FASM to bitstream, one
  process where `fasm2frames` + `xc7frames2bit` needed two
- [prjxray-db](https://github.com/openXC7/prjxray-db) — the bitstream database the assembler reads
- [openFPGALoader](https://github.com/trabucayre/openFPGALoader) — programming the board over JTAG

Supported device families: Spartan-7, Artix-7, Kintex-7 and Zynq-7.
Demo designs live in the [demo-projects](https://github.com/openXC7/demo-projects) repository; their CI matrix shows which
board/design combinations pass on the current toolchain.

## 1. Prerequisites

- Linux (or macOS x86; Windows users should use the container option)
- `git`
- A Series 7 development board and its USB cable (JTAG, usually FTDI-based)
- ~10 GB of free disk space

## 2. Install the toolchain

Pick one of the four options below. Nix is the recommended path because it
gives you one shell with all tools, consistent versions, and nothing installed
into your system.

### Option A: Nix (recommended)

Install the Nix package manager:

```sh
sh <(curl -L https://nixos.org/nix/install) --daemon
```

Enable flakes by adding this to `~/.config/nix/nix.conf` (or `/etc/nix/nix.conf`):

```
experimental-features = nix-command flakes
```

Then enter a shell with the complete toolchain:

```sh
nix develop github:openXC7/toolchain-nix
```

The shell sets up `PATH`, `PYTHONPATH`, `PRJXRAY_DB_DIR`, and the chip database
variables automatically. First run downloads everything — the shell prompt
should change to `[nix(openXC7)]` when you are in.

### Option B: Container (podman / docker)

For Windows, WSL, or macOS, or if you prefer a fully isolated environment:

```sh
git clone https://github.com/openXC7/toolchain-nix
cd toolchain-nix/container
make build
make run
```

Inside the container, clone the demo projects and build as usual (see below).
You can also build an image directly with
`nix build -L ".#dockerImage.x86_64-linux"` and run it with `docker run`.

### Option C: Apio

The simplest pip-installable option:

```sh
pip install apio
apio install system
```

See the [Apio documentation](https://github.com/FPGAwars/apio) for supported
boards and usage.

### Option D: Build from source

The `toolchain-installer` repository has a script that downloads, builds and
installs everything into `/opt/openxc7`:

```sh
git clone https://github.com/openXC7/toolchain-installer
cd toolchain-installer
./toolchain-sources-builder.sh
source /opt/openxc7/export.sh   # adds tools to PATH etc.
```

Building from source takes a while (yosys, nextpnr, fpga-as and the database),
but it works on any Linux without Nix.

The Makefiles build with the openXC7/nextpnr engine. If you already have a
prefix from an older checkout, rerun the builder from an up-to-date clone
(`git pull`): a prefix built by the archived nextpnr-xilinx 0.9.x line has
neither the `xilinx_gen.py` database generator nor `fpga-as`.

## 3. Your first design: blinky

The demo projects repository contains a `blinky` project for many boards.
Pick the one that matches your board, for example the Digilent Arty A7:

```sh
git clone https://github.com/openXC7/demo-projects
cd demo-projects/blinky-digilent-arty
```

Build the bitstream:

```sh
make
```

`make` runs the whole flow: Yosys synthesis, nextpnr-xilinx place and route,
bitstream assembly. When it finishes you have:

| File            | What it is                                  |
| --------------- | ------------------------------------------- |
| `blinky.json`   | Synthesized netlist                         |
| `blinky.fasm`   | Placed and routed design (FASM format)      |
| `blinky.bit`    | Final bitstream, ready to program           |

`fpga-as` assembles the bitstream in one step directly from the FASM. It
replaced the `fasm2frames` + `xc7frames2bit` pair, assembles the same
configuration for every design in [demo-projects](https://github.com/openXC7/demo-projects),
and is 8x to 112x faster on them.

Program the FPGA:

```sh
make program
```

This invokes `openFPGALoader --board <BOARD> --bitstream blinky.bit`. The
`BOARD` name is defined in each project's `Makefile`. If the LED does not
blink, see [Troubleshooting](#6-troubleshooting).

On other boards, the steps are identical — only the directory changes:

| Project                     | Board          | Family   | Part                | openFPGALoader `--board` |
| --------------------------- | -------------- | -------- | ------------------- | ------------------------ |
| `blinky-digilent-arty`      | Digilent Arty A7   | artix7 | `xc7a35tcsg324-1`   | `arty`                   |
| `blinky-digilent-basys-3`   | Digilent Basys 3   | artix7 | `xc7a35tcpg236-1`   | `basys3`                 |
| `blinky-digilent-zybo`      | Digilent Zybo Z7-10 | zynq7 | `xc7z010clg400-1`   | `zybo_z7_10`             |
| `blinky-qmtech`             | QMTech Kintex-7    | kintex7 | `xc7k325tffg676-1`  | `qmtechKintex7`          |
| `blinky-stlv7325`           | Sitlinv STLV7325   | kintex7 | `xc7k325tffg676-1`  | `stlv7325`               |
| `blinky-kc705`              | Xilinx KC705       | kintex7 | `xc7k325tffg900-2`  | `kc705`                  |
| `blinky-genesys2`           | Digilent Genesys 2 | kintex7 | `xc7k325tffg900-2`  | `genesys2`               |

The toolchain has no board-specific binaries: any supported Series 7 board can
be targeted, provided the correct `FAMILY`, `PART`, `BOARD` and pin
constraints are set.

### What happens under the hood

Each demo project is a few files. `blinky-digilent-arty` contains:

- `blinky.v` — the Verilog design
- `blinky.xdc` — pin and timing constraints (openXC7 dialect of XDC)
- `Makefile` — selects `FAMILY`, `PART`, `BOARD` and `PROJECT`, includes `../openXC7.mk`

The shared `openXC7.mk` defines the build rules:

1. `yosys -p "synth_xilinx ..."` — synthesize to a JSON netlist
2. `nextpnr-xilinx --chipdb ... --xdc ... --json ... --fasm ...` — place & route
3. `fpga-as --prjxray_db_path ... --part ...` — assemble the bitstream

Environment variables the Makefiles use (exported automatically by the Nix
shell, or set them yourself when building from source):

- `NEXTPNR_XILINX_DIR` — the openXC7/nextpnr installation; its chip database
  generator is under `share/nextpnr`
- `PRJXRAY_DB_DIR` — prjxray database
- `<FAMILY>_CHIPDB` — chip database directory, e.g. `ARTIX7_CHIPDB` for artix7.
  If unset, `openXC7.mk` generates the database on first use, which takes
  minutes to hours; CI and the Nix chipdb derivation provide prebuilt `.bin`
  files, and this variable points at their directory.

## 4. Next steps

Once your board blinks, try:

- Another blinky project from the table above — compare the flow, not the code
- `litex-ddr-arty-s7` or `litex-minimal-arty-s7` — a LiteX SoC with DDR support
- `picosoc`, `vexriscv` or `serv` — small RISC-V SoCs
- `primitive-tests` — standalone tests for FPGA primitives (LUTs, DSPs, BRAM, IO logic)

The [test matrix dashboard](https://openXC7.github.io/demo-projects/) shows
the current pass/fail state of every demo project on recent CI runs — useful
to check that your board/design combination is expected to work.

### Your own project

Copy an existing blinky directory, then edit four things:

```make
FAMILY  = artix7        # one of spartan7, artix7, kintex7, zynq7
PART    = xc7a35tcsg324-1
BOARD   = arty          # openFPGALoader board name
PROJECT = mydesign      # name of your top module and .xdc file
```

Add `mydesign.v` and `mydesign.xdc` in the same directory, then `make`.

## 5. Where to get help

- Issues: [openXC7/nextpnr](https://github.com/openXC7/nextpnr/issues),
  [openXC7/demo-projects](https://github.com/openXC7/demo-projects/issues)
- Chat: the [openXC7 Matrix room](https://matrix.to/#/#openxc7:matrix.org)
- More documentation: `nextpnr/docs` in the source tree

## 6. Troubleshooting

**`make` reports missing `nextpnr-xilinx` or `fpga-as`**
You are not in the toolchain environment. Enter it (`nix develop
github:openXC7/toolchain-nix`), shadow the container, or source
`/opt/openxc7/export.sh` if you built from source. `toolchain-installer`
release 1.0.0 predates `fpga-as`; rebuild the prefix from the current main
branch.

**`make` wants to rebuild a chip database and fails on `xilinx_gen.py`**
`openXC7.mk` runs the openXC7/nextpnr engine's generator from
`$NEXTPNR_XILINX_DIR/share/nextpnr/himbaechel/uarch/xilinx/gen/`. A prefix
installed by the archived nextpnr-xilinx 0.9.x line has no such file. Rerun
`toolchain-sources-builder.sh` from an up-to-date `toolchain-installer`
checkout, or enter the Nix shell.

**`make` fails with an openXC7/distribution release package**
The Makefiles expect the Nix shell, the container or a `toolchain-installer`
prefix. Current release packages from
[openXC7/distribution](https://github.com/openXC7/distribution) (checked with
`2026-11-27` on macOS arm64) differ in three ways:

- Their `nextpnr-xilinx` is the engine itself. It takes the part in
  `--device` and the XDC and FASM as `-o xdc=` and `-o fasm=`, and stops with
  `unrecognised option '--xdc'`. The Nix shell installs a small wrapper under
  the same name that translates the `openXC7.mk` flags.
- The chip databases are prebuilt in `share/nextpnr/himbaechel/xilinx/`, one
  `chipdb-<die>.bin` per die, and `nextpnr-xilinx` finds the right one from
  `--device`. There is no `xilinx_gen.py`, so `make` stops while trying to
  build the per-part `.bin` file `openXC7.mk` looks for.
- There is no `fpga-as`. The package has `fasm2frames` and `xc7frames2bit`.

To run `make` as written, use the Nix shell or the container. With a
release package, run the steps from the distribution
[README](https://github.com/openXC7/distribution#use) by hand. For
`blinky-digilent-arty`, with `OXC` set to the package directory:

```sh
yosys -p "synth_xilinx -flatten -abc9 -arch xc7 -top blinky; write_json blinky.json" blinky.v
nextpnr-xilinx --device xc7a35tcsg324-1 -o xdc=blinky.xdc -o fasm=blinky.fasm --json blinky.json
DB=$OXC/share/nextpnr/external/prjxray-db/artix7
fasm2frames --part xc7a35tcsg324-1 --db-root $DB blinky.fasm > blinky.frames
xc7frames2bit --part_file $DB/xc7a35tcsg324-1/part.yaml --part_name xc7a35tcsg324-1 \
  --frm_file blinky.frames --output_file blinky.bit
```

**`make program` cannot find the cable**
Check the board is connected and visible:

```sh
openFPGALoader --detect
```

On Linux, FTDI cables need the right permissions; see the
[openFPGALoader installation notes](https://github.com/trabucayre/openFPGALoader#installation)
for udev rules.

**Programming succeeds but the design does nothing**
A `.bit` can assemble and program successfully and still be wrong — e.g. after
a truncated intermediate file. Delete the build artifacts (`make clean`) and
rebuild. Check your `FAMILY`/`PART` in the `Makefile` against the board, and
your pins in the `.xdc` against the board schematic.
