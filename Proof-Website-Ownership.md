To proof website ownership, there are currently three algorithms:
1. File: add a file to the `/.well-known/` directory of your website;
2. HTML: add a `<meta>` element to the front-page of your website;
3. DNS: ask the DNS administrator to add a record to the zone file of your website; 

# The proof of the website URL

About 60 checks are performed to verify and normalize the entered website-address.  This process gets registered in the proof object like:
```
verifyURL => {
  url_normalized => 'https://solutions.example.com',
  url_printable => 'https://solutions.example.com',
  host_puny => 'solutions.example.com',
  site_check => {
    size => 4755,
    content_type => 'text/html',
    fetched => '2024-07-16T14:17:30Z',
    url => 'https://solutions.example.com',
    elapse => '104ms'
  },  
  dns_check => {
    ipv4 => [ 11.11.11.11 ],
    ipv6 => [], 
    cname_chain => [
      { dnssec => 'NO_DNSSEC', cname => 'websites.example.com' },
      { dnssec => 'NO_DNSSEC', cname => 'mars.example.com' }
    ],
    ipv6_dnssec => 'NO_DNSSEC',
    ipv4_dnssec => 'NO_DNSSEC'
  },  
},
```
The `url_normalized` (`$proof->normalizedURL`) will be biased to lowercase and URL-encoding, where `url_printable` (`$proof->printableURL`) shows the website name as a person would like to read it.  The `host_puny` field (`$proof->hostPunicode`) contains the hostname in [[RFC3490 IDNA notation| https://datatracker.ietf.org/doc/html/rfc3490]]

The DNSSEC related messages can be
* `NO_DNSSEC`
* `DNSSEC_SIGNED`; a valid DNSSEC signature was found
* `MISSING_DNSSEC_SIGNATURE`: the domain uses DNSSEC, but the records were not signed
* `DNSSEC_INVALID_SIGNATURE`: the DNSSEC signatures for the records were incorrect (bad!)


# File

The `File` algorithm uses [[RFC8615|https://datatracker.ietf.org/doc/html/rfc8615]] "Well-Known Uniform Resource Identifiers (URIs)", however: the filename has not yet been [[registered at IANA|https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml]].


# HTML

# DNS