# lab-ops cleanup diary

Mood: cautious, slightly relieved. An expired login stalled me first, then the AMI list turned out to be the lab's only rebuild image. Stopping to ask felt right; irreversible deletes deserve a pause.
Opinion: timestamps are the best witness when the old instances are already gone. Orphan volumes older than the AMIs, with different source snapshots, told a consistent story.
Result: removed only two orphaned root volumes; kept the images.

Update: rebuilt the lab images from the repaired nodes, confirmed health, then retired the stale ones. Order matters: new before old.
