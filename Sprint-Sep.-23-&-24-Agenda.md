## Goals

* Build personal connections between the IU and SDSC members of the Comet team working on virtual cluster.
* Document roles and processes for supporting virtual clusters.
* Finish draft of virtual cluster infrastructure architecture.
* Development initial implementations of the virtual cluster API.
* Lay down timeline and roadmap for remainder of development and deployment.

## Venue

The sprint will be held in room E-145 at [SDSC](http://www.sdsc.edu/about_sdsc/visitor_info.html). This room is on the same floor as the main lobby in the new wing. Rick will meet the IU team at 8:30 a.m. in the SDSC lobby on Wednesday to guide them.

## Food

Snacks and lunch will be provided. Dinner location and times will be chosen during the meeting.

## Notes

This is for guidance, and will be adapted as the days progress. There are a few times that are fixed, like the visits by outside groups like OSG. Breaks will be taken as needed based on how well everyone is focusing (or not).

## Hacking

This time is being setting aside for working (coding, testing, etc.). Goals and teams will be formed during the meeting. The evenings are not intended to be all-nighters, but the space is available for work as long as anyone wants to keep working.

### Wednesday, Sep. 23

| Start      | End         | Topic                  | Lead, Participants | Slides |
| ---------- | ----------- | ---------------------- | ------------------ | ------ |
| 8:30 a.m.  | 9:00 a.m.   | Coffee & Introductions | All                | |
| 9:00 a.m.  | 10:00 a.m.  | Background             | Phil, Rick         | [Slides](http://users.sdsc.edu/~rpwagner/CometAgendaBackground.pdf) |
| 10:00 a.m. | 11:00 a.m.  | Demo & Tutorial        | Trevor, Dima       | [Slides](https://cloudup.com/cju8SQEC01F), [Slides](https://docs.google.com/presentation/d/1XNrhj_aqexR8nWA1FdVZzTdsOxYf7xkiQ9coHc-aiGA/edit?usp=sharing) |
| 11:00 a.m. | 12:00 p.m.  | OSG Use Case | Edgar, Terrence from OSG-CMS | |
| 12:00 p.m. | 1:00 p.m.   | Lunch | All| |
| 1:00 p.m. | 2:00 p.m. | Development Process | Rick, Trevor | |
| 2:00 p.m. | 3:00 p.m. | Meet & Greet | SDSC Comet Team | |
| 3:00 p.m. | 4:00 p.m. | Architecture & API Design | Rick, All | |
| 4:00 p.m. | Dinner | Hacking | Teams | |
| Dinner | TBD | Hacking | Teams | |

### Thursday, Sep. 24

| Start      | End        | Topic                  | Lead, Participants | Slides |
| ---------- | ---------- | ---------------------- | ------------------ | ------ |
| 8:30 a.m.  | 9:00 a.m.  | Coffee | All                | |
| 9:00 a.m.  | 10:00 a.m. | Status Update             | Rick, Teams         | |
| 10:00 a.m. | 11:00 a.m. | Hacking   | Teams       | |
| 11:00 a.m. | 12:00 p.m. | Security | Scott Sakai | |
| 12:00 p.m. | 1:00 p.m. | Lunch | All| |
| 1:00 p.m. | 4:00 p.m. | Hacking | Teams | |
| 4:00 p.m. | Dinner | Hacking | Teams | |
| Dinner | TBD | Hacking | Teams | |

## Outcomes & Actions

### Source Code Repositories

The Nucleus code has been broken in to different repositories to enable building various components outside of Rocks, like the CLI which will be hosted on [PyPI](https://pypi.python.org/pypi). The nucleus-roll will pull down these repositories during build to create the packages for production deployment.

* [nucleus-common](https://github.com/sdsc/nucleus-common) for shared models, data formats, etc.
* [nucleus-cli](https://github.com/sdsc/nucleus-cli) has the command line client.
* [nucleus-service](https://github.com/sdsc/nucleus-service) has the REST API and its web service, and the services for managing components (network, Slurm, etc.)
* [nucleus-doc](https://github.com/sdsc/nucleus-doc) consolidates documentation from the other repos.

### Actions

See the issues for each repository.
