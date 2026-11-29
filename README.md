# Headcount example

A small shop with a Flagsmith experiment, checked by [Headcount](https://github.com/ayushagarwalhere/headcount) the way any other repository would use it: one step in [`.github/workflows/headcount.yml`](.github/workflows/headcount.yml),

```yaml
- uses: ayushagarwalhere/headcount/action@v1
```

and one committed file, [`.headcount/experiment.json`](.headcount/experiment.json). Nothing from Headcount's own repository is copied in except the shop.

Open pull requests here plant a fault the unit tests cannot see; Headcount's check fails them.
