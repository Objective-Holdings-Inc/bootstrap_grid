# bootstrap_grid

Responsive Grid Layout and List for Flutter - Forked and improved

This package has no third-party layout dependencies. Grid tiers use Bootstrap-style width breakpoints from `MediaQuery`.

## Breakpoints

`BootstrapCol` spans are selected from the current window width:

| Tier | Minimum width |
| --- | --- |
| `xs` | `< 576` |
| `sm` | `≥ 576` |
| `md` | `≥ 768` |
| `lg` | `≥ 992` |
| `xl` | `≥ 1200` |
| `xxl` | `≥ 1600` |

Unset larger tiers fall back to the next smaller defined span.

## Responsive Grid Layout

With `BootstrapRow` and `BootstrapCol` you can get the same behavior of [bootstrap](https://getbootstrap.com) Grid System

Give every col the width it shall occupy at every size category assuming the total width is 12

```dart
        BootstrapRow(
          children: [
            BootstrapCol(
              lg: 12,
              child: Container(
                height: 100,
                alignment: Alignment(0, 0),
                color: Colors.purple,
                child: Text("lg : 12"),
              ),
            ),
            BootstrapCol(
              xs: 6,
              md: 3,
              child: Container(
                height: 100,
                alignment: Alignment(0, 0),
                color: Colors.green,
                child: Text("xs : 6 \r\nmd : 3"),
              ),
            ),
            BootstrapCol(
              xs: 6,
              md: 3,
              child: Container(
                height: 100,
                alignment: Alignment(0, 0),
                color: Colors.orange,
                child: Text("xs : 6 \r\nmd : 3"),
              ),
            ),
            BootstrapCol(
              xs: 6,
              md: 3,
              child: Container(
                height: 100,
                alignment: Alignment(0, 0),
                color: Colors.red,
                child: Text("xs : 6 \r\nmd : 3"),
              ),
            ),
            BootstrapCol(
              xs: 6,
              md: 3,
              child: Container(
                height: 100,
                alignment: Alignment(0, 0),
                color: Colors.blue,
                child: Text("xs : 6 \r\nmd : 3"),
              ),
            ),
        )

```

<img src="https://raw.githubusercontent.com/mohamed-selim-a/ResponsiveGrid_Flutter/master/images/1.jpg" width="300"> <img src="https://raw.githubusercontent.com/mohamed-selim-a/ResponsiveGrid_Flutter/master/images/2.jpg" height="300">

## Responsive Grid List

`BootstrapList` works differently in that you only specify a desired width for the items and spacing, and it will decide how many items shall fit in a line, and the width of the item and spacing will change (only small change) to fill the entire width

```dart
    BootstrapList(
        desiredItemWidth: 100,
        minSpacing: 10,
        children: [
          1,
          2,
          3,
          4,
          5,
          6,
          7,
          8,
          9,
          10,
          11,
          12,
          13,
          14,
          15,
          16,
          17,
          18,
          19,
          20
        ].map((i) {
          return Container(
            height: 100,
            alignment: Alignment(0, 0),
            color: Colors.cyan,
            child: Text(i.toString()),
          );
        }).toList()
    )

```

<img src="https://raw.githubusercontent.com/mohamed-selim-a/ResponsiveGrid_Flutter/master/images/3.jpg" width="300"> <img src="https://raw.githubusercontent.com/mohamed-selim-a/ResponsiveGrid_Flutter/master/images/4.jpg" height="300">

## License

`bootstrap_grid` is **source-available** under the
[Objective Holdings Source-Available License 1.0](https://github.com/Objective-Holdings-Inc/bootstrap_grid/blob/main/LICENSE.md) (`LicenseRef-Objective-Holdings-SAL-1.0`). It is not open
source.

- **Free to use** as a dependency of your own product or service, for individuals and for organizations whose group
  (the organization plus every company it controls, is controlled by, or shares control with), in its last completed
  fiscal year, had gross revenue of US$30 million or less **and** raised US$30 million or less in equity or debt
  financing.
- **Commercial license required** if either figure is above US$30 million. You have 90 days after the end of the fiscal
  year in which you crossed it. Contact `licensing@git.objective.holdings`.
- **No forks, ports or competing libraries**, for anyone, except a temporary fork used only to send us a pull request.
- **Contributions welcome** under our [Contributor License Agreement](https://github.com/Objective-Holdings-Inc/bootstrap_grid/blob/main/CLA.md). See [CONTRIBUTING.md](https://github.com/Objective-Holdings-Inc/bootstrap_grid/blob/main/CONTRIBUTING.md).

This summary is not the license. [LICENSE.md](https://github.com/Objective-Holdings-Inc/bootstrap_grid/blob/main/LICENSE.md) is the binding text.

Versions published before 2026-12-29 (up to commit
`34380166a9beb7d6f836d6d2cd430eeca8a49770`) were released under the MIT License and remain under it, for those versions
only.

Material that another owner licenses is listed in [THIRD-PARTY-NOTICES.md](https://github.com/Objective-Holdings-Inc/bootstrap_grid/blob/main/THIRD-PARTY-NOTICES.md).
