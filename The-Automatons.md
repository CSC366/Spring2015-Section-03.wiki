# Team
* Ian Smith-Grove _@ismithgr_
* Josh Terrell _@joshterrell805_
* Carson Carroll _@ccarroll511_
* Yu Huang _@yuheng08_
* Andrew Gilbert _@andyg0808_

# Q/A Session
### Matching criteria
1. Are there custom matching rules required? If so, how will we be provided the custom matching rules? Is there a specific way we must implement the custom matching rules?

2. Are we implementing a match-tightness lever? If so, how magical is it supposed to be? Is that up to us?

3. What should happen if we have contradictory data in two records, or if we have records we want a human to look at? Do we need an interface for that? How does human input get logged for the audit?

4. Are we to write our own versions of algorithms, or should we expect to be stitching things together from parts?

5. Are there design patterns that you can point us toward for strict auditing requirements like the ones in this project?

### Source data
1. Is there any kind of link between the individual providers and the organizations? In the example, you describe Dr. John Smith, the practice, and Dr. John Smith, the doctor. Is there a way to represent the tie between them?

2. Does every individual also have a practice they are working under?

3. What purpose do the individuals serve?

4. The input data specification of providers does not include an entry for ID. Just want to make sure that each provider has a unique id, is this correct? If not, how else would we map sid to mid?

### Output data
1. Are there any output requirements for naming columns? Any recommendations of schemes you find versatile?