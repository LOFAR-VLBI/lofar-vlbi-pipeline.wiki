Attending: Marcin, Jonny, Martin, Étienne, Matthijs, Neal, Nadia, Roland, Gulay, Emmy, Jack, Frits, Sagar, Alex D., Leah

Apologies: Marco B., Cristiana, Deepika, Jurjen

* Busy week recap
  * new github organisation
  * Next busy week: Timing -- early September / last week of August. Location -- Poland? Manchester?
* Software updates
  * lofar_helpers (none reported)
  * facet_selfcal (none reported)
  * singularties / flocs - new containers released sometime next week
* Automated processing update
* Technical round table
  * Jonny: trying to run calibrator selection in one of Frits' latest images. Errors with not finding a certain AMD library which does exist in the image. Can run DP3 outside of cwl run. Maybe cwl isn't finding the LD_LIBRARY path?
    * CWL creates a fresh environment every time it runs so need to pass paths etc. to cwltool every time you run it (--preserve-environment flag)
* AOB
  * Gulay: are there any plans to keep data scheduled for deletion that have >10 international stations?
  * Next meeting 14 March