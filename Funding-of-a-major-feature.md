There have long been requests for an easy way to import images along with data using External Import. Until now the extension is not able to handle nested structures and import into several tables at once, which is necessary for creating `sys_file_reference` records. I have pretty clear ideas about how this feature could be implemented, but – since it is a lot of work - I am looking for funding.

I am looking for a budget of about 4,000 €.

The actual deliverables are:
* the possibility to import parent-child records linked by an IRRE relation in one go (NOTE: in many cases, it is already possible to import related records by running two consecutive imports: first the children, then the parents, but this does not work for scenarios where data is also attached to the relation)
* the possibility to handle 1-to-many relations in a normalized import structure (currently External Import handles each row of imported data separately and thus can handle only denormalized input sources)
* sample image import functions (this is so variable that not all cases can be covered, but the sample functions will provide a solid base for developing one's own)

The first pledges are already in:
- 1200 € by [Idéative](https://www.ideative.ch/)
- 750 € by [BENDOO](https://www.bendoo.nl/)
- 250 € by Benni Mack
- 250 € by [mehrwert](https://www.mehrwert.de/)
- 50 € by Tomas Norre

If you are interested in supporting this development sprint, please contact me via the TYPO3 Slack or [by mail](mailto:francois.suter@ideative.ch).