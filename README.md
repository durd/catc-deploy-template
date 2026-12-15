# catc-deploy-template

Deploys a single Day-N template to Cisco Catalyst Center managed devices or
site scopes, with checks that catch what CC would reject or deploy wrongly.

In CC's UI, **Provision Templates** pushes a Day-N template to devices without
a full provision. This script does the same kind of deploy through CC's
template deploy API, from the command line. It adds what helps with many
devices at once:
- choosing targets by site, from a file or with filters
- checks before anything is sent
- per-device values from JSON
- staged rollouts
- write memory afterwards

See [Features](#features) and the sections below.

```bash
# Show the targets, the values each device gets and the checks; deploy nothing
./catc_deploy_template.py --host cc.example.com --template "Fix-NTP" \
  --site "Global/Area/Building" --recursive --param ntp_server=10.0.0.1 --dry-run

# Then deploy: one device first, then 10 at a time, asking between batches
./catc_deploy_template.py --host cc.example.com --template "Fix-NTP" \
  --site "Global/Area/Building" --recursive --param ntp_server=10.0.0.1 --batches 1,10
```

Tested against Catalyst Center 3.2.3. Other releases may return API responses
the script doesn't expect, so start with `--dry-run` (and `--debug`) there.

The script was `cc_deploy_template.py` in
[durd/scratch](https://github.com/durd/scratch). It works the same under its
new name, so only the file name in your commands changes.

## Setup

The script needs Python 3.12 or newer (any patch release, e.g. Ubuntu 24.04's
3.12.3) and the packages in `requirements.txt`; it exits with a clear message on
older Pythons. Set up a virtual environment in `venv/` (ignored by git):

```bash
python3 -m venv venv
venv/bin/pip install -r requirements.txt
```

Run it with the venv's Python, e.g. `venv/bin/python catc_deploy_template.py ...`,
or `source venv/bin/activate` first. On hosts where `python3` is older than 3.12
(RHEL 8's system Python is 3.6), create the venv with a newer interpreter,
e.g. `python3.12 -m venv venv`.

The script is a single file, so it can also be copied to a host on its own; it
only needs `requests`.

Credentials come from environment variables, otherwise you are prompted:

```bash
export CC_USER="myuser"
export CC_PASS="mypassword"
```

`--help` lists every option with examples.

## Features

- Target devices individually with `--device`, or from a file with `--device-file`
- Target all devices under a site with `--site`
- Optionally recurse below a site path with `--recursive`
- Filter by device family with `--family`, device role (access, distribution, core, ...) with `--role`, and SNMP contact with `--contact`
- Limit to models with `--include-platform` (e.g. `C9300`)
- Exclude devices by model with `--exclude-platform` (e.g. `2960S`), SNMP contact with `--exclude-contact`, and name with `--exclude-device` or `--exclude-file`
- Apply per-device parameter overrides from JSON
- Shows the targets and the template parameters each device gets before deploying
- Staged rollouts with `--batches`, asking before each next batch
- Skips devices whose series isn't one of the template's device types, which CC would reject
- Stops if the template isn't in a network profile assigned to the targets' sites (directly or through a composite)
- Stops if a device gets no value for a required template variable, and warns about missing optional ones and unknown parameter names
- `--preview` renders the template through CC for one target and writes the config to a file to review before deploying
- Supports dry-run and confirmation prompts; `--debug` also prints the JSON sent to CC and CC's raw task output
- Waits for task and deployment status completion
- Prints when it started, and on any exit when it finished and how long it took
- Writes the deployed config to device memory by default, like CC provisioning (skip with `--no-save`)
- `--save-only` writes memory on the targets without deploying, e.g. after a deploy whose save didn't run

## Examples

```bash
./catc_deploy_template.py \
  --host cc.example.com \
  --template "Fix-NTP" \
  --device 10.1.1.10 \
  --device sw02 \
  --param ntp_server=10.0.0.1

./catc_deploy_template.py \
  --host cc.example.com \
  --template "Fix-NTP" \
  --site "Global/Area/Building" \
  --family switch \
  --role access \
  --dry-run

./catc_deploy_template.py \
  --host cc.example.com \
  --template "Fix-NTP" \
  --site "Global/Area/Building/Floor 1" \
  --exclude-platform 2960S \
  --exclude-file not-provisioned.txt \
  --dry-run

./catc_deploy_template.py \
  --host cc.example.com \
  --template "Fix-NTP" \
  --device-file devices.txt \
  --dry-run
```

## Template parameters

For several parameters, repeat `--param`. Each value is read as JSON when it
is valid JSON, otherwise kept as text:

```bash
./catc_deploy_template.py \
  --host cc.example.com \
  --template "Access-Baseline" \
  --site "Global/Area/Building" \
  --param ntp_server=10.0.0.1 \
  --param mgmt_vlan=10 \
  --param 'trunk_vlans=[10,20,30]' \
  --param 'banner=Authorized access only' \
  --dry-run
```

| `--param` | Template gets |
| --- | --- |
| `ntp_server=10.0.0.1` | text `10.0.0.1` (not valid JSON) |
| `mgmt_vlan=10` | number `10` |
| `'trunk_vlans=[10,20,30]'` | list `[10, 20, 30]` |
| `enabled=true` | boolean `true` |
| `site_code=007` | text `007` (leading zero isn't valid JSON) |
| `'mgmt_vlan="10"'` | text `10`, use JSON quotes to force a string |
| `'banner=Authorized access only'` | text, quote the whole argument for the shell |

Per-device values go in a JSON file keyed by hostname or management IP. They
override `--param` values with the same name:

```json
{
  "sw01.example.com": {"mgmt_vlan": 110, "trunk_vlans": [110, 120]},
  "10.1.1.11": {"mgmt_vlan": 210}
}
```

```bash
./catc_deploy_template.py \
  --host cc.example.com \
  --template "Access-Baseline" \
  --site "Global/Area/Building" \
  --param ntp_server=10.0.0.1 \
  --param mgmt_vlan=10 \
  --params-file params.json \
  --dry-run
```

Values in the file can be nested lists and dicts. They're passed to CC unchanged;
whether a template can loop over them depends on CC and the template language,
so try a nested value on one lab device first.

`--params-file -` reads the same JSON from stdin, e.g. generated by another tool.
The username and deploy confirmation are then asked on the terminal; without one
(cron, CI) set `CC_USER`/`CC_PASS` and pass `--yes`:

```bash
generate-params | ./catc_deploy_template.py \
  --host cc.example.com \
  --template "Access-Baseline" \
  --site "Global/Area/Building" \
  --params-file - \
  --dry-run
```

The dry run shows the parameters each device ends up with, so check it before
deploying.

## Template checks

The template must already be committed in Catalyst Center. Before deploying,
the script checks the template against the targets, and `--dry-run` runs the
checks too:

- The template does not need any device series/models attached to it. If it has
  some, CC only deploys to those: see [Device type check](#device-type-check).
- It does need a network profile: see [Network profile check](#network-profile-check).
- Every device must get a valid value for each required variable: see
  [Template variable check](#template-variable-check).

### Device type check

CC only deploys a template to the device families and series listed as its
device types. The script compares each target's family and series in inventory
with those types. Before showing the targets, it skips the devices that don't
match and lists them:

```text
Checking the template's device types...
  Template is for: Cisco Catalyst 9300 Series Switches

Skipping 1 device(s) of other types, CC would reject them (--skip-type-check sends them anyway):
  Hostname          Management IP  Platform           Series
  ----------------  -------------  -----------------  -------------------------------------
  sw09.example.com  10.1.1.19      WS-C2960X-48FPD-L  Cisco Catalyst 2960-X Series Switches
```

- Without the check, CC 3.2.3 rejects them as "not applicable ... mismatch of
  deviceType or softwareType or softwareVersion" and leaves them out of the
  deployment result.
- The model (`productType`) isn't compared, because inventory names stacks
  differently.
- The template's software type (e.g. IOS-XE) only gives a note for devices that
  run another one.
- A template with no device types isn't checked.
- `--skip-type-check` sends every device to CC.

### Network profile check

The template must be in a network profile assigned to each target's site, as CC
provisioning requires. It can be attached to the profile directly or inside a
composite template. A profile on an area covers the buildings and floors below
it, unless a site below has its own profile of the same type.

```bash
./catc_deploy_template.py \
  --host cc.example.com \
  --template "Fix-NTP" \
  --site "Global/Area" --recursive \
  --only-covered \
  --dry-run
```

```text
Checking the template's network profiles...
  Profile Campus-Access (in composite Campus-DayN): Global/Area/Building A (3 site(s))

1 device(s) are on sites none of these profiles is assigned to:
  Hostname          Management IP  Site
  ----------------  -------------  ------------------------------
  sw21.example.com  10.1.2.21      Global/Area/Building B/Floor 1
Skipping them (--only-covered), 5 device(s) left.
```

- Without `--only-covered`, the run stops at that list.
- It also stops if the template isn't in any profile, or if CC can't list a
  profile's templates (that needs 2.3.7.9 or later).
- `--skip-profile-check` turns the check off, e.g. for a one-off template that
  isn't in a profile.
- `--debug` prints each profile's site list and which profile covers each
  device.
- On new sites or profiles, first dry-run it on a site you know is covered and
  on one you know isn't.

### Template variable check

The script reads the variables of the version being deployed and checks the
value each device gets:

| Finding | Result |
| --- | --- |
| A required variable with no default has no value on some device | **Stop** |
| A pick-list value isn't one of its choices (case matters) | **Stop** |
| A single-choice pick list gets a list | **Stop** |
| An `IPADDRESS` variable isn't a plain IPv4 or IPv6 address (no `/24`) | **Stop** |
| An optional variable, or one with a default, has no value | Warning. CC uses the default, or nothing |
| A `--param` or `--params-file` name isn't a template variable | Warning (usually a typo) |
| A `--params-file` key matches no target | Note |
| A variable is bound to a source (inventory, profile, ...), a system variable like `__device`, or marked "not a variable" (`{% set %}`) | Not checked, listed as `Not checked, set by CC or the template` |

```text
Template variables without a value:
  Variable   Required  Default  Missing on                                  Result
  ---------  --------  -------  ------------------------------------------  -------
  mgmt_vlan  yes       -        2 of 6: sw03.example.com, sw05.example.com  STOP
  banner     no        -        all 6                                       warning

Template variables with a value the template doesn't allow:
  Variable  Value  Expected        Devices
  --------  -----  --------------  -------
  ssh_only  yes    one of YES, NO  all 6
```

Pick lists are checked because CC's API accepts any value. Only the form in
CC's UI limits you to the choices. The template then gets the value as given:

```jinja
{% if ssh_only == "YES" %}
line vty 0 15
 transport input ssh
{% endif %}
```

On 3.2.3, a real deploy with `yes` for a `YES`/`NO` list went through without
an error and took the wrong branch. Here `--param ssh_only=yes` would leave the
block out. With an `{% else %}`, a typo lands in the else branch instead.

- A list value is checked item by item.
- `--debug` prints the variables as CC returned them, with sensitive defaults
  hidden. If CC doesn't return them, the script says so and doesn't check.
- `--skip-param-check` turns the check off, e.g. when CC marks a `{% set %}`
  local as required.

Templates that use `__device` or `__interface` get `resourceParams` for each
target, so CC can fill these in from the device. Without them, CC 3.2.3 fails
the deploy with `NCTP10092: Implicit variable(s) ... require resourceParams`.

### Preview

`--preview` has CC render the template for one target, with the same params the
deploy would send, and writes the result to
`preview-<hostname>-v<version>.txt`. It renders the first target by hostname,
or the one you name. It runs after the checks, so it works with `--dry-run`:

```bash
./catc_deploy_template.py \
  --host cc.example.com \
  --template "Access-Baseline" \
  --site "Global/Area/Building" \
  --params-file params.json \
  --preview sw01 --dry-run
less preview-sw01.example.com-v12.txt
```

- If CC reports `validationErrors` or returns no config, the run stops, even
  without `--dry-run`. To deploy anyway, run without `--preview`.
- If CC won't render the version being deployed, the script renders by
  template ID, which may give the working copy. The output says which one it
  rendered.
- A block an `{% if %}` skipped is simply missing from the file. Check the
  parts that depend on pick-list values.
- Only you can read the file, as it holds sensitive values in clear text.

## Choosing devices

`--device` takes a management IP or a hostname, either short (`sw01`) or full
(`sw01.example.com`). A short name that matches several devices is skipped;
use the full hostname instead.

`--device-file FILE` takes one name per line, with `#` comments. Paths are cut
to their last part, so `grep -l` output over config backups named after the
devices works as is:

```bash
grep -rlPz --exclude-dir=.git 'ntp server 10\.9\.9\.9' . > devices.txt
./catc_deploy_template.py --host cc.example.com --template "Fix-NTP" \
  --device-file devices.txt --dry-run
```

Names that aren't in inventory are listed with the reason and skipped, and the
count is repeated below the target table. `--strict` stops instead.

`--site PATH` takes the full path. It covers devices assigned directly to that
site. Add `--recursive` to include the areas, buildings and floors below it.

### Filters

Filters narrow the devices from `--device`, `--device-file` and `--site`.
Matching ignores case.

| Option | Keeps or skips devices whose |
| --- | --- |
| `--family switch` | family contains the text (keeps) |
| `--role access` | role is exactly this (keeps); `UNKNOWN` roles are left out |
| `--contact noc` | SNMP contact contains the text (keeps) |
| `--include-platform C9300` | model or series contains the text (keeps) |
| `--exclude-platform 2960S` | model or series contains the text, e.g. `WS-C2960S-48FPS-L` (skips) |
| `--exclude-contact TEXT` | SNMP contact contains the text (skips) |
| `--exclude-device NAME` | hostname (short or full) or management IP is this (skips) |
| `--exclude-file FILE` | same as `--exclude-device`, one per line, `#` comments (skips) |

- Repeating an option matches any of its values. Different options must all
  match. Exclusions apply last.
- Names match exactly (`sw1` isn't `sw10`). Wildcards `*` `?` `[...]` match
  more, e.g. `--exclude-device 'lab-*'` or `'10.1.1.*'`. Quote them.
- In contacts, a wildcard has to match the whole contact. `'noc@*'` matches
  `noc@example.com` but not `NOC Team <noc@example.com>`. CC reads the contact at
  inventory sync, so a recent change may not show yet.
- Excluded devices are listed with the reason. An exclusion or
  `--include-platform` that matches nothing gets a note, as it's usually a typo.

### What else removes targets

After the filters, in this order:

1. Devices CC doesn't list as `Reachable` are skipped and listed.
   `--include-unreachable` keeps them.
2. The [device type check](#device-type-check).
3. The [network profile check](#network-profile-check).

The target table shows what's left, with `UNKNOWN` roles in red.

## Staged rollouts

`--batches` deploys a few devices at a time, in hostname order. The last size
repeats, so `1,5,10` means 1, then 5, then 10 at a time:

```bash
./catc_deploy_template.py \
  --host cc.example.com \
  --template "Fix-NTP" \
  --site "Global/Area" --recursive --family switch \
  --batches 1,5,10
```

The target table gets a `Batch` column. Between batches the script asks:

```text
Continue with batch 2 (5 device(s))? [y/N/a=all remaining/s=skip it]
```

| Answer | Does |
| --- | --- |
| `y` | Runs the next batch |
| `N` or Enter | Stops and lists the devices not deployed |
| `a` | Runs all remaining batches without asking |
| `s` | Skips the next batch and asks again about the one after it |

- Each batch is saved before the next one starts.
- With `--yes`, or after `a`, the run stops on its own if a batch didn't reach
  all its devices. Devices CC skips as already on this version count as
  reached.
- Devices a batch didn't reach are listed after it, and again at the top of the
  final list of devices that weren't deployed.
- About 10 devices per batch has worked well on 3.2.3. Batches of 30 devices
  that already had the template were very slow or never finished.

To resume a rollout, put the hostnames from the final `Not deployed` list in a
file and run the same command with `--device-file` instead of the original
targets. Running the original command again also works, but it sends every
finished device to CC again (slow, see above), and it deploys whatever version
is latest by then.

## Saving config

After a deploy, the script runs write memory on the devices CC deployed to, as
CC provisioning does. It doesn't save devices CC skipped as already on this
version. `--no-save` leaves the running config unsaved.

`--save-only` runs write memory without deploying. It takes the same targets,
filters and `--batches`, and doesn't need `--template`. Use it when a deploy
went through but the save didn't. Running the deploy again won't save those
devices, because CC skips them as already deployed.

```bash
./catc_deploy_template.py \
  --host cc.example.com \
  --device-file not-saved.txt \
  --save-only --dry-run
```

Write memory saves the whole running config, including changes this script
didn't make.

## More examples

Try a new template on one lab device, and read what CC would push:

```bash
./catc_deploy_template.py --host cc.example.com --template "Access-Baseline" \
  --device lab-sw01 --params-file params.json --preview --dry-run
```

All C9300 access switches in a building, except two being replaced:

```bash
./catc_deploy_template.py --host cc.example.com --template "Fix-NTP" \
  --site "Global/Area/Building" --role access --include-platform C9300 \
  --exclude-device sw07 --exclude-device sw08 --dry-run
```

Everything under an area except lab switches, in batches of 10, without
prompts (with `CC_USER` and `CC_PASS` set). It stops after any batch that misses
a device:

```bash
./catc_deploy_template.py --host cc.example.com --template "Fix-NTP" \
  --site "Global/Area" --recursive --exclude-device 'lab-*' \
  --batches 10 --yes
```

Push again to devices that already have this template version, e.g. after
someone changed the config by hand:

```bash
./catc_deploy_template.py --host cc.example.com --template "Fix-NTP" \
  --device sw01 --device sw02 --force
```

Devices owned by one team, going by SNMP contact:

```bash
./catc_deploy_template.py --host cc.example.com --template "Fix-NTP" \
  --site "Global/Area" --recursive --contact 'noc@*' --dry-run
```

## Options

Run `--help` for the full list. Grouped by purpose, with defaults:

| Option | Default | What it does |
| --- | --- | --- |
| **Connection** | | |
| `--host HOST` | required | Catalyst Center hostname or IP |
| `--insecure` | off | Don't verify CC's TLS certificate |
| `--timeout SEC` | 600 | Longest wait for each CC task or deployment |
| **Template** | | |
| `--template NAME` | required, except with `--save-only` | Template name. The latest committed version is deployed |
| `--project NAME` | | Project, when the name exists in several |
| `--param KEY=VALUE` | | A value for every device (repeatable). See [Template parameters](#template-parameters) |
| `--params-file FILE` | | Per-device values as JSON; `-` reads stdin |
| `--force` | off | Push even to devices already on this version |
| **Targets** | | |
| `--device NAME` | | Device by IP or hostname (repeatable) |
| `--device-file FILE` | | Devices from a file |
| `--site PATH` | | Devices on a site (repeatable) |
| `--recursive` | off | With `--site`, also the sites below |
| `--strict` | off | Stop if a device isn't found, instead of skipping it |
| `--include-unreachable` | off | Keep devices CC doesn't list as reachable |
| Filters | | See [Filters](#filters) |
| **Checks** | | |
| `--skip-type-check` | off | Don't skip devices of other types |
| `--skip-profile-check` | off | Don't check network profiles |
| `--only-covered` | off | Skip devices on uncovered sites, instead of stopping |
| `--skip-param-check` | off | Don't check template variables |
| `--preview [DEVICE]` | off | Render the config for one device to a file |
| **Running** | | |
| `--dry-run` | off | Show everything, deploy nothing |
| `--yes` | off | Don't ask before deploying or between batches |
| `--batches N[,N...]` | one batch | Deploy in batches; see [Staged rollouts](#staged-rollouts) |
| `--save` / `--no-save` | save | Write memory on deployed devices |
| `--save-only` | off | Only write memory, don't deploy |
| `--save-wait SEC` | 60 | Wait before saving, used only when CC can't confirm the deploy finished |
| `--debug` | off | Print what CC returned and the requests sent to it |

The script refuses these combinations: `--save-only` with `--no-save` or
`--preview`, and `--only-covered` with `--skip-profile-check`.

Environment variables:

| Variable | Use |
| --- | --- |
| `CC_USER`, `CC_PASS` | Credentials. Without them you are asked on the terminal |
| `NO_COLOR` | Any non-empty value turns off red highlights (`STOP`, `UNKNOWN` roles, preview errors). They're off anyway when output is piped |

`--debug` prints the deploy request with every parameter value, sensitive ones
included. Keep that in mind before you paste the output anywhere.

### Exit status

The script exits with 0 only when every target was reached: deployed (and
saved, unless `--no-save`), or already on this template version. It exits with 2 for a bad option,
and with 1 otherwise:

- an error or a failed check, or `Aborted` at the prompt
- a batched run that stopped early, or had a batch skipped with `s`
- CC didn't deploy to some devices. They're listed under `Not deployed`, and the
  last line says how many, e.g. `Not deployed on 2 of 40 device(s), listed above`.

A dry run exits with 0 when the checks pass.

## Troubleshooting

| Message | What to do |
| --- | --- |
| `Template '...' not found` | The name is case-sensitive. Check it, and `--project` if you gave one |
| `Template name exists in several projects` | Add `--project` |
| `Template '...' has no committed version` | Commit the template in CC |
| `Site '...' not found` | Give the full path, starting with `Global/` |
| `Note: no devices directly on this site` | Add `--recursive` |
| `matches several devices (...)` | Use the full hostname |
| `Skipping N device(s) not reachable in CC` | Fix reachability in CC, or `--include-unreachable` |
| `isn't attached to any network profile` | Attach it to a profile in CC, or `--skip-profile-check` |
| `doesn't belong on those sites` | `--only-covered`, or check the profile's sites |
| `Stopping: required template variables have no value` | Add the values with `--param` or `--params-file` |
| `Result: nothing was deployed. Use --force to push again.` | The devices already have this version. Use `--force` to push anyway |
| `Can't confirm the deploy has finished, waiting 60s` | CC gave no deployment ID. Raise `--save-wait` for slow devices |
| `Timed out waiting for task` | Raise `--timeout`, and check the task in CC |
| `No terminal to ask for 'Username:'` | Set `CC_USER` and `CC_PASS`. For the deploy prompt, pass `--yes` |
| `Rate limited, waiting Ns...` | Nothing. The script waits and retries |

## How deploys are tracked

This is how the script handles CC 3.2.3, and why the output looks the way it
does.

- **Small deploy requests.** CC cuts its deploy task text off at 1023
  characters. That text is the only place CC names the devices it deployed to
  and the ones it skipped as already on this version. So each batch goes to CC
  as several smaller requests, sized from the template name so the answer fits
  (6 devices for a short name), and is saved once at the end. If an answer is
  cut off anyway, all its devices count as deployed and are saved.
- **Deployment status.** When CC deploys something, it returns a deployment ID.
  The script then reads the result for each device: deployed, already on this
  version, or failed, and saves the deployed ones once CC reports them done,
  with no fixed wait. It waits for this status because the deploy task alone
  ends about 20 seconds before the devices are done.
- **Devices left out.** CC 3.2.3 leaves devices it didn't deploy to out of that
  result, even when the deployment as a whole says SUCCESS. The script names
  them, with CC's reason if the task text has one, and doesn't count them as
  deployed.
- **Without a deployment ID**, the script goes by the task text and waits
  `--save-wait` seconds before saving. If a request has both new and
  already-deployed devices, the text doesn't say which is which, so all of them
  are saved. That's harmless, just one extra write memory.

## License

MIT, see [LICENSE](LICENSE). The same notice is at the top of
`catc_deploy_template.py`, so a copy of the script carries it on its own. Keep
it there when you copy or change the script.

Improvements are welcome as a pull request.
