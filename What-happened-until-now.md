- [October 2019](#october-2019)
  * [Changes to the Core](#changes-to-the-core)
  * [Improved Docs](#improved-docs)
  * [Optimize Code Generators](#optimize-code-generators)
  * [More extensions on Crowdin](#more-extensions-on-crowdin)
  * [Next steps](#next-steps)

## October 2019

### Changes to the Core

The core recieved its first [YAML configuration](https://github.com/TYPO3/TYPO3.CMS/blob/master/.crowdin.yaml) for Crowdin which will be later be used for the Crowdin integration.

Furthermore the `xlf` files have been improved to better support translators at Crowdin:

- Replace the dummy string `messages` with the path to the file
- Add the attribute `resname` which is shown in Crowdin

![](https://user-images.githubusercontent.com/1905663/66448941-984ed880-ea53-11e9-9e6f-1f7c4d56c809.png)

To adopt the latter changes, the following PhpStorm search & replace can be used:

```
Search: (?<!resname=.*)(?!.*resname=)id="([^"]+)"
Replace: id="$1" resname="$1"
Use Regex
File mask: *.xlf
```

### Improved Docs

The latest changes in the xlf files have also been reflected in the [official docs](https://docs.typo3.org/m/typo3/reference-coreapi/master/en-us/ApiOverview/Internationalization/XliffFormat.html)

### Optimize Code Generators

Code which is generated automatically should follow the best practices as well. The generated xlf files will follow the best practices as well.

- Changes to [extension_builder](https://github.com/FriendsOfTYPO3/extension_builder/) have been already merged. 
- Changes to [mask_export](https://github.com/IchHabRecht/mask_export/) are currently peinding

### More extensions on Crowdin

The following extensions are already using Crowdin and are happy to get your contribution:

- [blog](https://crowdin.com/project/typo3-extension-blog)
- [codehighlight](https://crowdin.com/project/typo3-extension-codehighlight)
- [extension_builder](https://crowdin.com/project/typo3-extension-extensionbuilder)
- [news](https://crowdin.com/project/typo3-extension-news)
- [tt_address](https://crowdin.com/project/typo3-extension-ttaddress)
- [yoast_seo](https://crowdin.com/project/typo3-extension-yoastseo)

The following extensions are on Crowdin available but are missing the ingration by the maintainers:

- [beuser_fastswitch](https://crowdin.com/project/typo3-extension-beuserfastswitch)
- [bootstrap_package](https://crowdin.com/project/typo3-extension-bootstrappackage)
- [crawler](https://crowdin.com/project/typo3-extension-crawler)
- [cs_seo](https://crowdin.com/project/typo3-extension-csseo)
- [gridelements](https://crowdin.com/project/typo3-extension-gridelements)
- [rx_shariff](https://crowdin.com/project/typo3-extension-rxshariff)
- [solr](https://crowdin.com/project/typo3-extension-solr)

**If you want to bring your extension to Crowdin**: Follow this [guide](https://github.com/TYPO3-Initiatives/crowdin/wiki/How-to-bring-your-extension-to-Crowdin).

### Next steps

There are still some issues on current translation server regarding export. Therefore the translations of the Core are not yet fully imported. Oncet this is solved, the core can be also be translated on Crowdin.

After that it is planned to work on the API again to export the translation and make those new translations available for TYPO3 installations.
