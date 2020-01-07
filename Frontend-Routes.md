## Frontend Routes
* ```Root```
  * ```App```
    * ```Modal```
    * ```TopNav```
    * (Component)
    * ```Footer```

Components to render between NavBar and Footer

* ```/```
  * ```Splash``` or ```Redirect to /latest```
* ```/latest```
  * ```Redirect to Splash``` or ```RecentIndex```
  * ```LeftNavBar```
* ```/create-set```
  * ```AuthModal``` or ```CreateSetForm```
  * ```CreateCardForm```
* ```/:username```
  * ```LeftNavBar```
  * ```SetIndexByDate```
  * ```SortAndFilter```
* ```/:setId/:setTitle```
  * ```LeftStudyNavBar```
  * ```ShowCard```
  * ```ForwardAndBackButton```
  * ```EditBar```
  * ```CardIndex```
* ```/:setId/edit```
  * ```LeftNavBar```
  * ```SetIndexByDate```
  * ```SortAndFilter```
* ```/:setId/learn```
  * ```Left Learn Nav```
  * ```Card```
  * ```Answer boxes```
* ```/:setId/write```
  * ```LeftStatsTracker```
  * ```AnswerInputForm```
