1. Domain of NP co-reference
    * Currently only handles pronouns and names of persons
    * Pyongyang in Sent_A and Pyongyang in Sent_B?
        * [lorelei_1](https://github.com/umr4nlp/sst_demo/blob/master/annotations/lorelei_1.sst.txt#L185)
        * snt3
    * Whether to extend to org, locs, etc
    
2. Grouping of co-references
    * How to resolve `we` (or `they`) ?
        * [lorelei_1](https://github.com/umr4nlp/sst_demo/blob/master/annotations/lorelei_1.sst.txt#L222)
        * snt6
       ```
       We know that the visit is making big news there in Seoul.
       # assuming `we` refer to the agents of the interview, i.e. author and Kong Dan Oh, but this complicates our chain structure
            :coref(
                # same(s6w/we, aut)
                # same(s6w/we, s5s/she)
            )
       ```
    * possible that we may need another label
   
3. Some temporal rels captured within AMR
    * Whether to have reduncant triples in super-structure as well (for consistency) ?
        * [lorelei_2](https://github.com/umr4nlp/sst_demo/blob/master/annotations/lorelei_2.sst.txt#L202)
        * snt2
            
4. Argument Order Consistentcy in Triples
    * Follows the format:
    
        ```rel(Chilid, Parent)```
    * In modality, this means the modal source always occurs as the second Arg
    
5. Syntactic Sugar in Modality annotation?
    * When a modal source changes
        * [lorelei_2](https://github.com/umr4nlp/sst_demo/blob/master/annotations/lorelei_2.sst.txt#L218)
        * snt3
      ```
          Specifically Russian prosecutors charged that Pope had stolen secrets relating to a high-speed Russian torpedo.
          :modality(
            A: n-ary relation
                pos(aut, s3p3/Russian_prosecutors, s3s/steal-01)
                pos(aut, neg(s3p3/Russian_prosecutors, s3s/steal-01)
              B: sequence of triples
                pos(aut, s3p3/Russian_prosecutors)
                pos(s3p3/Russian_prosecutors, s3s/steal-01) 
        )

      ```

6. Modality in a quesetion
    * [lorelei_2](https://github.com/umr4nlp/sst_demo/blob/master/annotations/lorelei_2.sst.txt#L261)
    * snt6
    
7. Aspectual links
    * [xinhua_1](https://github.com/umr4nlp/sst_demo/blob/master/annotations/xinhua_1.sst.txt#L335)
    * snt1
    * `initiate`

8. Quantification
    * [xinhua_1](https://github.com/umr4nlp/sst_demo/blob/master/annotations/xinhua_1.sst.txt#L367)
    * snt4, snt5, snt7
    
9. Temporal chains in Hypothetical situations
    * what should the main predicate of conterfactual statements link to, i.e. what should be its head?
        * [xinhua_1](https://github.com/umr4nlp/sst_demo/blob/master/annotations/xinhua_1.sst.txt#L484)
        * snt12, snt16, snt17
        * as Discourse Relation: 'Comparison', 'Contingency', 'Temporal'

10. Error in AMRs?
    * What if we suspect there exists an error in the original AMR of the sentence?

11. Discourse Relation