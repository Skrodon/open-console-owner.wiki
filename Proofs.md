This page lists implementation details of various proof algorithms, and how to use them.
The proof data presented has a generic component, and a proof specific component.

# Generic structure

```json
{ "algorithm": "<feature> <method>",
  "version": "<schema>",
  "<feature>": "<name>",
  "verified": "<datetime>",
  "expires": "<datetime>",
  "quality": { "<factor>": "<value>" },
  "score": 42
}
```
An example for the `version` is "`website file 20240714`". In the list below, the `feature` to be proved is the main entry.  The `method` described how the prove was generated.  The `schema` is the version of the implementation, represented by a date.

The `verified` tells when this proof got checked.  Field `expires` is optional, and shows when this proof should not be used anymore. Over time, the same proof may be revisited, which will change the `verified` and `expires`.  Proofs may also be withdraws.  Therefore, services are not allowed to save the proofs themselves: they are not cacheable.  The format is `YYYY-mm-DDTHH:MM::SSZ`, for instance `2024-07-15T21:13;27Z`.  The trailing 'Z' stands for 'Zulu', which is the same as timezone GMT.

The `score` is computed from the values in the `quality` specification.  A higher number means a better proof. Zero (0) means: the feature is only claimed, not proven in any way. This score computation depends on the proof method used, and includes different factors as listed in the `quality` structure.  You may use your own algorithm to come to a score.  The formular and components can be found in the details below.

# Specific details

* `emailaddr` [[Proof Email Address]]
  * `email` by clicking on a link in an email
* `website` [[Proof Website Ownership]]
  * `file`, by adding a file to the website
  * `html` by adding a line to the main HTML page
  * `dns` by adding a record to DNS
*