# Changes in can4vscp-kelvin-ntc10k

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Corrected spelling in documentation, MDF and comments, the CAN4VSCP bus name and mailto links.
- Updated license to CERN (9eae9fe)
- Fixed link to change-log (444ee2b)
- Fixed events and register descriptions (2f2c77e)
- Cleaning up (251a04c)
- Changed license to MIT (763652b)
- Fixed links (3da2bb1)
- Fixed links to changed URL's (b94b3c7)
- Removed unused doc libs (89dd785)
- Fixed header file name changes (8c3bb03)
- Retired old manual (3f892eb)
- Changed liunk to manual (9d25f20)
- Fixed some typos (42ffa30)
- Updated readme (ca6910d)
- Converted schema to kicad (690edeb)
- Addded config info (293685e)
- Removed lyx (aa611be)
- Added .nojekyll (30a16f1)
- Added logo to cover (24533cb)
- Removed old pdf manual (d1f5a87)
- Removed sidebar logo (c76cd51)
- Updated README with correct links (18c0fa1)
- Fixed cover (b17c33f)
- Changed links (ec8a0e6)
- Added initial text for new manual (b473424)
- Updated firmware (2bc6dcc)

## v1.2.7 - 2020-05-15

- init timer is now 2500 ms instead of 250 ms (56be504)
- Moved manual to docsify (6b5abbd)
- Updated to work on new compiler (dc7e180)
- Updated dates (11cfb75)
- Added new link to bit timing (9f6d6c5)
- RA4 set to input to prevent collision with VCAP circuits in PIC18F2580. Brown out raised to maximum (3V & 4.6V). Valuable input from Anders Forsgren, AJE Electronics AB. (2459852)
- Fixed some minor typos (88a9b89)
- Fixed reference to sensor 0 in low/hig registers (d4da2c7)
- Fixed mdf bugs in control registors refering to sensor 0 on all (503a7f5)
- Fixed default value for unit (e476d98)
