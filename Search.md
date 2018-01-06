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


