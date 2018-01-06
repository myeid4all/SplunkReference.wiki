**Search Bar**
> * Search supports wildcard and can limit Search by time. 
> * Default Search job will remain active for 10 minutes. Shared Result will be active for 7 days and will render same result to shared people. 
> * Search Result can be exported in Raw, CSV, JSON and XML

**Search Type**
> * Fast Mode - Field Discovery is disabled
> * Verbose - Returns much field and events 
> * Smart (Default) - Toggles based on Search 

Search Results can be saved using `Save As` as Reports, Events, Dashboard

**Search Types**
>Wild Card - Err* - Will match Err, Error, Errored etc
> Booleans - NOT OR AND - Default AND.
> * Boolean Order - 1.NOT, 2.OR, 3.AND. Use () to control of order. 
`Ex: Error NOT (Success or Pass) - OR will be evaluated first and then NOT`
>* Exact Phrase - Place within Quotes. Ex: `"Error Event"`
>* Escape Characters - Use backslash \. Ex: `Error \"Channel\"`

**Transforming Commands** - Search that translates data or events to Statistics or Visualization which transforms data to data table 

**Time Abbreviations** - Ex: `-30s`
> * s - Seconds, m - minutes, h - hour, w - week, mon - month, y - year
> * @ - Round down to nearest unit. Ex: -30m@h. If current time is 9.40, events from 9 will be returned

Example: 
* `sourcetype=access earliest=-2h latest=-1h`
* `sourcetype=access earliest=01/10/2018:12:00:00`

**Pipls** - | 
>Use to pass current result to next 