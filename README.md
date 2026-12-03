# Globasa API

## Entry Import Error Codes

- `1`: `entry-import.php` no input file
- `10`: `entry-import.php` custom error handling form 
- `11`: `init-entry.php` required block error. Possible vendor script error.
- `12`: `init-entry.php` config block error.
- `255`: uncaught error, likely in `entry-import.php` or `init-entry.php`.

## Example Import Error Codes

- `20`: custom error handling from `src/example.php`