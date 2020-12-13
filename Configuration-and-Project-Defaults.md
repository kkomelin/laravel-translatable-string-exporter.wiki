## Configuration variables and defaults

| Config variable | Default       | Meaning  |
|:--------------- |:-------------:|:-------- |
| `directories`    | `app`, `resources` | Directories to search in. |
| `patterns`       | `*.php`, `*.js` | File patterns to search for. |
| `allow-newlines` | `false`      | Indicates whether new lines are allowed in translations. |
| `functions` | `__`, `_t`, `@lang` | Translation function names. If your function name contains $ escape it using \\$ . |
| `sort-keys` | `true` | Indicates whether you need to sort the translations alphabetically by original strings (keys). It helps navigate a translation file and detect possible duplicates. |
| `add-persistent-strings-to-translations` | `false` | Indicates whether keys from the persistent-strings file should be also added to translation files automatically on export if they don't yet exist there. |

## Change configuration

To change the defaults, you might want to copy the config file into your project `config` folder and make changes in it:

```bash
php artisan vendor:publish --provider="KKomelin\TranslatableStringExporter\Providers\ExporterServiceProvider"
```
