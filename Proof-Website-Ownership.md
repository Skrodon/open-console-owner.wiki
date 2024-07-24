To proof website ownership, there are currently three algorithms:
1. File: add a file to the `/.well-known/` directory of your website;
2. HTML: add a `<meta>` element to the front-page of your website;
3. DNS: ask the DNS administrator to add a record to the zone file of your website; 

# Scoring

As all proofs, proofs of website ownership are scored.  In the future, you may be able to change the scoring yourself, but at the moment you have to filter acceptable proofs based on algorithm and standard score.

The proof of the website is based on:
1. no points when only the website url is checked: an unsupported claim.
2. a score for the website itself (20 points for valid DNSSEC)
3. a score for the algorithm used (40 points plus 10 points for smaller things)

The total score will therefore be between 40 and 70 (inclusive).

# The proof of the website URL

About 60 checks are performed to verify and normalize the entered website-address.  This process gets registered in the proof object like:
```json
"verifyURL": {
  "url_normalized": "https://solutions.example.com",
  "url_printable": "https://solutions.example.com",
  "host_puny": "solutions.example.com",
  "site_check": {
    "size": 4755,
    "content_type": "text/html",
    "fetched": "2024-07-16T14:17:30Z",
    "url": "https://solutions.example.com",
    "elapse": "104ms"
  },
  "dns_check": {
    "ipv4": [ "11.11.11.11" ],
    "ipv6": [],
    "cname_chain": [
      { "dnssec": "NO_DNSSEC", "cname": "websites.example.com" },
      { "dnssec": "NO_DNSSEC", "cname": "mars.example.com" }
    ],
    "ipv4_dnssec": "NO_DNSSEC",
    "all_dnssec": false
  }
}
```
The `url_normalized` (`$proof->normalizedURL`) will be biased to lowercase and URL-encoding, where `url_printable` (`$proof->printableURL`) shows the website name as a person would like to read it.  The `host_puny` field (`$proof->hostPunicode`) contains the hostname in [[RFC3490 IDNA notation| https://datatracker.ietf.org/doc/html/rfc3490]]

The DNSSEC related messages can be
* `NO_DNSSEC`; DNSSEC not in use for the domain in which the website is registered
* `DNSSEC_SIGNED`; a valid DNSSEC signature was found (good!)
* `MISSING_DNSSEC_SIGNATURE`; the domain uses DNSSEC, but the records were not signed
* `DNSSEC_INVALID_SIGNATURE`; the DNSSEC signatures for the records were incorrect (bad!)

# Standard for each proof: `study`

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
At the moment, none of the above fields are used for the score, although a case can be made to include the age (now-verified) of the proof.

# Algorithm 'file'

The `File` algorithm uses [[RFC8615|https://datatracker.ietf.org/doc/html/rfc8615]] "Well-Known Uniform Resource Identifiers (URIs)", however: the filename has not yet been [[registered at IANA|https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml]].

The `study` data contains an additional
```
"study": {
   ...,
   "use_https": true,                 # or false: about the website, so trust of communication
}
```
When `use_https` is true, it will score 10 points.

# Algorithm 'html'

The `HTML` algorithm adds a `<meta>` record to the front-page of the website.  No public documentation could be found for other implementations.

The `study` data contains an additional
```
"study": {
   ...,
   "use_https": true,                 # or false: about the website, so trust of communication
}
```
When `use_https` is true, it will score 10 points.

# Algorithm 'dns'

(Often someone else:) the DNS administrator adds the challenge record to the right zone file.

The `study` data contains an additional
```
"study": {
   ...,
   "txt_dnssec": true,
}
```
When `txt_dnssec` is true, it will score 10 points.  This expresses whether we have extra trust in the zone file.