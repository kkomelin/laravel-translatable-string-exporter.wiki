By default we collect and sort alphabetically first arguments of the 
`__()`, `_t()` and `@lang()` function calls 
in `*.js` and `*.php` files 
located in `app` and `resources` folders.

To change the defaults, you might want to copy config file into your project `config` folder and make changes in it:

```bash
php artisan vendor:publish --provider="KKomelin\TranslatableStringExporter\Providers\ExporterServiceProvider"
```
