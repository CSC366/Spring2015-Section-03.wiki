# Team
* Ian Smith-Grove _@ismithgr_
* Josh Terrell _@joshterrell805_
* Carson Carroll _@ccarroll511_
* Yu Huang _@yuheng08_
* Andrew Gilbert _@andyg0808_

# Q/A Session
### Matching criteria
* Are there custom matching rules required? If so, how will we be provided the custom matching rules? Is there a specific way we must implement the custom matching rules?
> Yes. Rules will be provided by the client in plain English. You must be able to accommodate changes to the rules. i.e No match may happen without a match on the last name. 

* Are we implementing a match-tightness lever? If so, how magical is it supposed to be? Is that up to us?
> That would be a nice feature to implement. It would go nice with the dashboard but it may be possible that not all rules can be quantified to fit in a lever. 

* What should happen if we have contradictory data in two records, or if we have records we want a human to look at? Do we need an interface for that? How does human input get logged for the audit?
> You should talk to the client when encountering ambiguous situations that someone with inside knowledge could solve. The core process should be fully automated. A data steward interface is optional and extra credit. The log should identify the person that made the decision and a reason for the decision.

* Are we to write our own versions of algorithms, or should we expect to be stitching things together from parts?
> You will be responsible for designing your own algorithms and implementing those designs. The algorithm should be able to easily adapt to the client's needs.

* Are there design patterns that you can point us toward for strict auditing requirements like the ones in this project?
> There are no specific patterns that you must follow. Feel free to use your creativity.

### Source data
* Is there any kind of link between the individual providers and the organizations? In the example, you describe Dr. John Smith, the practice, and Dr. John Smith, the doctor. Is there a way to represent the tie between them?
> No. Don't merge individuals and organizations.

* Does every individual also have a practice they are working under?
> Some providers will be marked as sole proprietors with a practice in their name. e.g. Dr. John Smith, the practice, and Dr. John Smith, the doctor. 

* The input data specification of providers does not include an entry for ID. Just want to make sure that each provider has a unique id, is this correct? If not, how else would we map sid to mid?
> Yes. Source data can be assigned an auto-incrementing ID value.  

### Output data
* Are there any output requirements for naming columns? Any recommendations of schemes you find versatile?

> The format for the output data will be provided along with the data. It will not be too complicated. 

# Submissions
ER Database model: https://docs.google.com/document/d/1Dqkxi79R_T_fN-Tp_nyNP4MvWRcU6hUxKkHzpfZ8IXs/edit?usp=sharing

Updated ER Database model: https://docs.google.com/document/d/17GTV0n_z7dBF5S0TVAf-Ya7emz_Ko91Ogdh5dE3ld6A/edit?usp=sharing