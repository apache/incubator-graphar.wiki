## Agenda

### Tuesday, April 18, 2023  7:30 PM China Time

#### Join Ali meeting: https://shorturl.at/qvyFG

- Introduction (@lixueclaire)
- Announcement / News
   - Release [Version 0.4.0](https://github.com/alibaba/GraphAr/releases/tag/v0.4.0)
- Progress Update
   - Optimize EdgesCollection (@lixueclaire)
   - Add validation in C++ writers (@lixueclaire)
   - Enable read data from s3 (@acezen)
- Discussion and Demos
   - GraphAr format update: add vertex-count file for storing edges [issue-126](https://github.com/alibaba/GraphAr/issues/126)
   - Introduce good first issues: https://github.com/alibaba/GraphAr/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22
- Open Discussion

### Tuesday, April 11, 2023  7:30 PM China Time

#### Join Ali meeting: https://shorturl.at/bpvwD

- Introduction (@acezen)
- Announcement / News
- Progress Update
   - Update file format design：add edge_count (@lixueclaire)
   - Enable read data from s3 (@acezen)
- Discussion and Demos
   - Modify the constructor of EdgesCollection to support to select edges for a range of vertex chunks (set the range of edge chunks aside)
   - Validate data types ([issue-127](https://github.com/alibaba/GraphAr/issues/127))
   - Improve high-level iterator: support random-access for EdgeIter? ([issue-78](https://github.com/alibaba/GraphAr/issues/78))
   - Summer code projects from GraphAr
   - Release v0.4.0
   - Road map update (Neo4j->gar->Nebula, Edge Index support, partition support (GraphAr format related issue））



### Tuesday, April 4, 2023 7:30 PM China Time

#### Join discord channel: https://discord.gg/d4Yvvzqk

- Kicking off community meetings (@acezen)
   - Objectives: informal, communicating between contributors, getting feedback …
   - Format: (30 minutes / weekly)
   - Time: Tuesday 7:30 PM
   - Tool: Discord
   - Shared file storage: Discord channel
- Announcement / News
   - New committer: @yixinglu
- Progress Update
   - Integrate GRIN (@lixueclaire)
- Discussion and Demos
   - Store the edge num information with `edge_count` files ([issue-130](https://github.com/alibaba/GraphAr/issues/130))
   - Add indices for edge ([issue-118](https://github.com/alibaba/GraphAr/issues/118)) & Add adjListInfo for EdgeInfo ([issue-47](https://github.com/alibaba/GraphAr/issues/47))
   - Improve high-level iterator ([issue-78](https://github.com/alibaba/GraphAr/issues/78))
   - The community building (any suggestion?)
