Some export formats supports adding format to the cell. The cell format options can be set into the column, in the controller, with `export_options` setter, or returned by the [[helper override|Helper Overrides]]. As different export formats are supported, but not all formats will support the same options for cell formatting, `export_options` must be a nested Hash, with export format as key, and cell format options Hash as value. The helper override must return the cell format options for the requested export format, as they have `format` argument.

CSV doesn't support cell formatting, so any format returned by helpers will be ignored, and formats set in `export_options[:csv]` too.

## XLSX

The format options supported are the ones supported by [add_style method](https://rubydoc.info/github/caxlsx/caxlsx/Axlsx%2FStyles:add_style) of Caxlsx gem. Also, `:width` is supported only in `export_options` of the column, and `export_column_header_style` helper, not in column override or export UI. If no width is defined for a column, `:auto` is used.

As different export formats are supported, but not all formats will support the same options for cell formatting, `export_options` must be a nested Hash, with export format as key, and cell format options Hash as value.

```ruby
conf.columns['actions'].export_options = {
      xlsx: {
        width: 50,
        alignment: {wrapText: 'true'},
        fg_color: 'FF000000',
        bg_color: 'FFFFFFED'
      }
    }
```