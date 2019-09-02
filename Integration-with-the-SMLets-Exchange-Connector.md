The [SMLets Exchange Connector](https://github.com/AdhocAdam/smletsexchangeconnector) also features integration into Azure Translation services for all New Work Items. In order for both of these integrations to work side by side, when Comments are translated the Comment will have an "Entered By" field of "Azure Translate/USER'S DISPLAY NAME"

The purpose is two-fold
1. Preserving the integrity of the Action Log is paramount to Service Manager and its auditing based nature. As such, this ensures a clear distinction for when translation occurs and who the translation was performed for
2. The workflow featured on SCSM Translate only will engage when the Comment is _not like_ "Azure Translate"

You of course can use the same API Key in both SCSM Translate and the [SMLets Exchange Connector](https://github.com/AdhocAdam/smletsexchangeconnector). But using two wholly seperate keys is still a supported configuration.