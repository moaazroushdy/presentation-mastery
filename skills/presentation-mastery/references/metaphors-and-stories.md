# Metaphors and Stories

## Contents
- What makes a good metaphor
- Rules
- Mapping slide format
- Metaphor bank
- Story structure
- Story rules

## What makes a good metaphor

- Comes from everyday life the audience already knows.
- Maps many parts, so it provides a whole vocabulary, not one comparison.
- Keeps one consistent logic from start to end.
- Explains behavior ("reading does not delete it"), not just appearance.
- Suits the audience (culture, seniority, tone).

## Rules

1. One main metaphor per talk.
2. Map it explicitly on one slide: metaphor part, real term, real example.
3. Say where it breaks, and use the break to teach the real difference ("real mail disappears after delivery; Kafka keeps a copy").
4. Use the metaphor word first in explanations, the technical term second, then keep the technical term.
5. Bring it back in the recap.
6. Drop a metaphor that needs long explaining.

## Mapping slide format

Three parts per card: a tag with the technical term, the metaphor meaning in one sentence, one real example from the project. Group into a flow row (the journey) and a "building" row (infrastructure).

Worked example, a post office for an event streaming platform:
- Producer = sender who drops a letter
- Topic = the bin for one type of mail
- Partition + key = counters; the same address always goes to the same counter
- Consumer + group = postmen; a team shares the routes
- Offset + commit = numbered letters and a "delivered" stamp
- Broker + cluster = one branch and the whole network
- Replication = the letter is copied in three branches
- Log = this post office keeps a copy after delivery (the twist)

## Metaphor bank

| Concept | Metaphor |
|---|---|
| Message queue | A line at a service counter |
| Event log | A ledger or a CCTV recording you can rewind |
| Cache | Notes on your desk instead of walking to the archive |
| Load balancer | A reception desk sending visitors to free staff |
| API | A waiter between the kitchen and the table |
| Database index | The index at the back of a book |
| Retry with backoff | Knocking, then waiting longer each time |
| Circuit breaker | A fuse in your home |
| Idempotence | A lift button: pressing it twice is the same as once |
| Backpressure | A shock absorber or a waiting room |
| Replication | The same notebook kept in three offices |
| Microservices | A restaurant kitchen with stations |
| Encryption | A locked box and who holds the key |
| CI/CD | A factory assembly line with inspection steps |
| Firewall / boundaries | Security gate: outside talks to the guard, not the vault |

## Story structure (60 to 90 seconds)

1. Character: a person or system the audience cares about.
2. Want: what they were trying to do.
3. Obstacle: what went wrong, with one real specific detail.
4. Turn: the insight or decision.
5. Result: what changed, with evidence if you have it.
6. Link: "this is why we are here today."

## Story rules

- True and specific: time, place, one concrete detail.
- Use two or three stories in a talk: in the hook, as proof in a middle section, and optionally at the close.
- End on the lesson in one sentence.
- If you have no real story, use a clearly labeled hypothetical scenario ("imagine...") rather than inventing a fact.
- Stories carry the emotion; slides carry the evidence.