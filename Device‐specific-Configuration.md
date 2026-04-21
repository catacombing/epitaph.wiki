Epitaph can be configured to avoid camera cutouts and rounded corners; the
following list provides example configurations to get started with specific
devices. See [configuration docs] for all available options.

To contribute configurations for new devices, please open an issue.

[configuration docs]: https://github.com/catacombing/epitaph/blob/master/docs/config.md

### Fairphone 5

```toml
[geometry]
height = 40
padding = 40

[modules]
left = ["Clock"]
center = []

[landscape]

[inverse_portrait.geometry]
height = 30
padding = 40
```