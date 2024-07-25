This page lists implementation details of various proof algorithms, and how to use them.
The proof data presented has a generic component, and a proof specific component.

# Generic structure

```json
{ "algorithm": "<feature> <method>",
  "version": "<version>",
  "<feature>": "<name>",
  "verified": "<datetime>",
  "expires": "<datetime>",
  "study": { "<factor>": "<value>" },
  "score": 42
}
```
An example for the `version` is "`20240714`", the version of the implementation, represented by a date. In the list below, the `feature` to be proved is the main entry.  The `method` described how the prove was generated.

The `verified` tells when this proof got checked.  Field `expires` is optional, and shows when this proof should not be used anymore. Over time, the same proof may be revisited, which will change the `verified` and `expires`.  Proofs may also be withdraws.  Therefore, services are not allowed to save the proofs themselves: they are not cacheable.  The format is `YYYY-mm-DDTHH:MM::SSZ`, for instance `2024-07-15T21:13;27Z`.  The trailing 'Z' stands for 'Zulu', which is the same as timezone GMT.

The `score` is computed from the values in the `study` facts.  A higher number means a better proof. Zero (0) means: the feature is only claimed, not proven in any way. This score computation depends on the proof method used, and includes different factors as listed in the `quality` structure.  You may use your own algorithm to come to a score.  The formular and components can be found in the details below.

## Standard for each proof: `study`

Each proof has a `study` block (`$proof->study`) which has collected information about results of the proof attempt.  Per algorithms, some fields are added.  But basically, this is:
```
"study": {
  "algorithm": "dns",                  # or 'file', or 'html'
  "version":   "20240718",             # the version of the algorithm
  "verified":  "2024-07-18T08:54:22Z", # when the verification was run
  "challenge": true,                   # the challenge was accepted
  ...                                  # more fields per algorithm
}
```
At the moment, none of the above fields are used for the score, although a case can be made to include the age (now minus verified) of the proof.

# Specific details

* `emailaddr` [[Proof Email Address]]
  * `email` by clicking on a link in an email
* `website` [[Proof Website Ownership]]
  * `file`, by adding a file to the website
  * `html` by adding a line to the main HTML page
  * `dns` by adding a record to DNS
*