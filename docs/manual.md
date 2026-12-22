# Example GRE plugin

A single-slice, fully sampled 2D spoiled GRE acquisition with a Cartesian PICS
reconstruction entry. It demonstrates how to package a sequence and its
reconstruction for Pulserver. The plugin is `example_gre`.

## Installation

Install between exams, using the account that owns the Pulserver interpreter.
The scanner must already have the core package versions listed in the release
manifest. The bundle installs the application wheel and plugin files; it uses
the existing core libraries without downloading dependencies or compiling code.

Download the installer and `SHA256SUMS` into the same directory. Check the
download, then select an unused plugin index of 50 or higher. For example:

```bash
sha256sum --ignore-missing -c SHA256SUMS
bash {{archive}} \
    --plugin example_gre --index 50
```

This installs the selected acquisition as PSD `pulserver50`. A different index
changes the suffix. The installer checks package versions and imports before
linking the plugin. It stops the design service; the next prescription starts
it again. Restart any separately managed reconstruction service after installation.

An occupied index is refused. Choose another index, or add `--replace` to replace
its sequence/reconstruction pairing. For a sequence-only entry, replacement also
removes the old reconstruction link: configure the required reconstruction before
using that slot.

## Example protocols

The bundle includes small-matrix starting prescriptions for each sequence.
Their source is in `examples/protocols/`; the build resolves the complete
parameter listing and records its units. The installed copy is
`BASE/plugins/{{package}}/{{version}}/example-protocols.json`.

With an interpreter that includes `install_plugin_protocols.py`, installation
adds the selected sequence's examples to the scanner protocol library at the
chosen index and runs the protocol-registration command. The examples appear
in the same category as the interpreter's Pulserver-Example protocol, with
their acquisition name and index in the title. Open the example, select the
site's coil and prescribe its position and coverage before Save Rx and prescan.

An older interpreter still receives the portable prescriptions; update its
protocol-import helper to add them to the native library. `--protocol-template`
selects another compatible site-exported template. Site protocols without the
installer's ownership marker are preserved. Replacing a slot retires its old
managed examples, keeping a recoverable backup.

These are starting prescriptions for functional checks, not clinical protocols.
The scanner evaluates the timing and hardware limits when the series is opened
and when Save Rx prepares the acquisition.

## Use on the scanner

Select PSD `pulserver50` for the example installation above. The same index has
the supplied PICS reconstruction entry. Prescribe the slice position and geometry,
then set the acquisition parameters:

| Parameter | Default | Units |
| --- | --- | --- |
| Flip angle | 12 | degrees |
| TE | 8 | ms |
| TR | 250 | ms |
| Readout and phase FOV | 220 | mm |
| Readout and phase matrix | 64 | samples and lines |

Complete the site's prescan and acquisition workflow. The sequence has no dummy
scans, noise prescan, acceleration or partial Fourier; the acquired data include
the initial transient. Inspect the reconstructed slice before extending the example.

## Develop a plugin from the template

Rename the distribution, import package and plugin entries; update
`plugin-release.json` and this manual for the actual acquisition. Add tests for
the sequence and reconstruction. `evaluate()` describes a representative repetition
and counts the scan; `generate()` creates the full sequence. Use the shared
libraries for numerical operations.

The source checkout includes `examples/limits.txt` and `examples/protocol.txt`:

```bash
pulserver design generate --plugins sequences --plugin example_gre \
    --limits examples/limits.txt --store ./designs --scan example \
    < examples/protocol.txt
```

The value block uses integer microseconds for TE and TR: 8000 and 250000 for
the defaults above. FOV values remain in mm.

## Installation reference

To inspect the bundle without installing it:

```bash
bash {{archive}} --extract extracted-plugin
```

The extraction directory must not already exist. On the scanner, the default
installation base is `/export/home/sdc/pulserver`; `--base-dir` selects another
base, and `--root` prefixes the scanner filesystem for a staged installation.
The installed manual and manifest are under `BASE/plugins/{{package}}/{{version}}`.
The manifest records the source commit, package versions and file checksums.

| Problem | Action |
| --- | --- |
| Index occupied | Choose another index or use `--replace` deliberately. |
| Core version mismatch | Use a bundle built for the installed interpreter environment. |
| Import check fails | Correct the site library before retrying. Plugin links stay unchanged, but the wheel may already have been updated. |
| Interpreter or PSD missing | Check the interpreter installation and selected base directory. |
| Data acquired without images | Check the reconstruction assigned to the index and its calibration. |

Software tests check packaging and plugin behaviour. Validate timing, scanner
playback and reconstruction for the prescribed protocol at the site; a successful
installation is not a scanner acceptance test.

