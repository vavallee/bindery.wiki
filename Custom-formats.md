# Custom formats

Custom formats were removed in v1.50.0 ([#1471](https://github.com/vavallee/bindery/issues/1471)). The `/api/v1/customformat` endpoints and the `custom_formats` table are gone, and the upgrade drops the table.

Search and grabbing never scored a release against a custom format, so formats created in earlier releases had no effect.

## See also

- [Quality profiles](Quality-profiles): which formats are grabbed and in what order.
- [Delay profiles](Delay-profiles): protocol hold-off timer, enforced on automatic searches.
