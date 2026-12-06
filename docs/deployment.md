# Deployment

Where the operational clones live and how a producer reaches the experiment it feeds. The install
steps themselves are in the README, [Install](../README.md#install).

## Operational installs

| Site | Clone | `--account` | ERA5 |
| --- | --- | --- | --- |
| `levante` | `/work/<development_project>/$USER/nrt-storyline-forcing` | `<development_project>` | the pool, `/pool/data/ERA5` |
| `lumi` | `/scratch/<development_project>/$USER/nrt-storyline-forcing` | `<development_project>` | CDS, cached in `/scratch/<development_project>/data/ERA5` |

The DestinE Climate DT workflow runs the driver from these paths by default, with `$USER` the
account on the producing machine. A clone anywhere else has to be named to it (`NRT_HPC_SCRIPT`).

On LUMI, set the shared cache in `nrt_forcing.conf` so the project downloads each day once:

```bash
NRT_ERA5_DIR=/scratch/<development_project>/data/ERA5
```

## Producer and destination

The caller passes the destination on every run: `--dest-dir` is the experiment's forcing
directory, `--dest-host` the machine that holds it, as an alias in the producing account's ssh
config. Leave `NRT_DEST_HOST` empty in an operational clone; a value there sends every run
without `--dest-host` to that machine.

| Producer | Destination | Transfer | Tested |
| --- | --- | --- | --- |
| Levante | MareNostrum 5 | rsync over ssh | yes, in production |
| LUMI | LUMI | local copy, no `--dest-host` | yes |
| LUMI | MareNostrum 5 | rsync over ssh | no |
| Levante | LUMI | rsync over ssh | no |

An ssh leg needs what the README's [Sites](../README.md#sites) section lists. When producer and
destination are the same machine, pass no `--dest-host`: LUMI does not accept an ssh login from
itself.

## Moving a clone to a new release

Between runs, once `pgrep -u "$USER" -f nrt_forcing.sh` prints nothing:

```bash
git fetch --tags && git checkout <tag> && ./nrt_forcing_check.sh
```

The release's CHANGELOG entry says whether setup has to run again.
