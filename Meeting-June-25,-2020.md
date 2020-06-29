# Progress updates on GSIP development

## Attending

- Joost van Ulden (NRCan)
- Eric Boisvert (NRCan)
- David Blodgett (USGS)
- Gregory Petrochenkov (USGS)
- Boyan Brodaric (NRCan)

## Agenda

1. Round table of progress
2. ~Demo’s~
3. ~Backlog review~
4. Strategy and actions

## Minutes

David & Gregory:

- We are off and running with Geoconex.us
- Focused on building PID’s (Persistent Identifiers) - redirecting to evolving landing pages
- Establishing linked data content on an as required bases
- Seeing engagement, people using PID’s for linked data
- Also deployed (working with internet of water team - Duke Univ.) [pygeoapi](https://github.com/geopython/pygeoapi) for landing pages
- Adding JSON-LD to support to [pygeoapi](https://github.com/geopython/pygeoapi) (via PR)
- Landing pages are now pointing to PID’s in PID server (https://github.com/internetofwater/geoconnex.us)
- Next steps: semantic layer, maybe using a plugin alongside pygeoapi (RDF/graph store)
- NOTE: USGS node is back up at https://cida-test.er.usgs.gov/chyld-pilot/app/index.html
- Links of interest: 
  - Urban flooding open knowledge network (UFOKN): https://github.com/UFOKN
  - http://gleaner.io

Eric:

- We should look at Gregory’s work for the UX
- GSIP now runs on AWS Fargate
- In the process of getting it deployed
- Some minor UX edits

Joost:

- Waiting on the USGS node to be back up to continue work on harvester - it's back up now

## Actions

- ~Schedule another follow up meeting in a month (Joost)~ - DONE: Scheduled for July 23, 2020
- ~Transfer repo to NRCan or GSIP (Joost)~ - DONE: Transferred to this repo
