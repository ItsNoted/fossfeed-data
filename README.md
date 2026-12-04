# FossFeed Data

A public, automatically refreshed JSON dataset of open-source projects indexed by [FossFeed](https://fossfeed.com).

## Download

- [Download projects.json](https://raw.githubusercontent.com/ItsNoted/fossfeed-data/main/projects.json) (available after the first successful sync)
- [Live FossFeed JSON export](https://fossfeed.com/api/projects.json)

```bash
curl --fail --location https://raw.githubusercontent.com/ItsNoted/fossfeed-data/main/projects.json --output projects.json
```

## Updates

The [dataset sync workflow](.github/workflows/sync-dataset.yml) is scheduled every 15 minutes, at minutes 7, 22, 37 and 52 (UTC), and can also be run manually from the Actions tab. GitHub may delay scheduled runs.

The workflow downloads the existing public FossFeed export, validates it, and writes formatted JSON. It commits only when the formatted export differs. If downloading or validation fails, the previously published dataset remains intact.

This repository is independent of the FossFeed application. The workflow does not query GitHub for project metadata or use FossFeed's scanner credentials.

Data is provided as-is and may lag the live site. Upstream fields may change over time. This is an export of the FossFeed index, not a guarantee of each project's current licensing, maintenance status, or security.

## License and attribution

FossFeed's compilation and original contributions are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE), to the extent FossFeed holds the relevant rights.

Suggested attribution: **Project data from [FossFeed](https://fossfeed.com), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).** Indicate modifications where applicable.

Third-party project names, descriptions, logos, trademarks, and other material remain subject to their respective rights and licenses. This dataset license does not relicense the underlying projects or grant rights that FossFeed does not hold.
