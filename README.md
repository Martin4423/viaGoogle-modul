# VIA CRM Module

VIA CRM module for EspoCRM - základní modul pro vývoj.

## Installation

### Build from source

1. Clone the repository
2. Run `npm install`
3. Run `npm run build`

## Development

```bash
npm run build  # Build the module
npm run watch  # Watch for changes
npm run deploy # Deploy to EspoCRM (requires .env config)
```

## Scaffold a New Module from this Template

Create a new EspoCRM module by cloning this repo and replacing names:

```bash
# Example: generate a new module named "MyModule" into ../MyModule
npm run scaffold:module -- --name MyModule --out ../MyModule \
  --author "Your Team" --desc "MyModule for EspoCRM"

# Then inside the new folder
cd ../MyModule
npm install
npm run build:zip
```

What gets replaced:
- PHP namespace `Espo\Modules\ViaCrm` -> `Espo\Modules\<YourName>`
- Client module id prefix `viacrm:` -> `<yourname>:`
- CSS classes/selectors/prefixes `.viacrm-...` -> `.<yourname>-...`
- Package and manifest metadata (name, author, description, tags)

## Features

- Základní struktura modulu
- Test controller endpoint
- Build systém integrace
