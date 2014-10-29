![UNDER CONSTRUCTION](http://www.textfiles.com/underconstruction/ArArea51Shadowlands5031Under-Construction.gif)

## General information

Hosts on the Internet are identified by their IP address. However, it would be impossible for a human to remember the IP addresses of the all the hosts they communicate with on a regular basis. In order for humans to more easily specify hosts, the *domain name system* (*DNS*) enables a *domain name* to be associated with a host. A domain name is a period-delimited list of *labels*, strings of (usually) alphanumeric characters. For instance `www.example.com` is a domain name containing the labels `www`, `example`, and `com`. A *domain* is the abstract object identified by a domain name.

Domains are organized hierarchically in what is essentially a reverse [trie](https://en.wikipedia.org/wiki/Trie) organized by label, not character. The *root domain*, commonly denoted `.`, is the root of the tree. All other domains are descendants of the root domain. The name of a child domain is formed by prepending a single label to the name of its parent. Thus, the domain `example.com` may have children `foo.example.com` or `bar.example.com` but not `bees.example.org`. Children of the root domain have one label and are referred to as *top-level domains* (*TLDs*). Examples include `com`, `org`, and `uk`.

Data about a host is contained within *resource records* (in the context of DNS, they're typically just called *records*). A record is associated with a domain and describes some aspect of it. For example, an `A` (address) record contains the IPv4 address of a domain.

## Cyder and DNS

Cyder's terminology is nonstandard for unknown reasons.

## Further reading

- RFC 1034
- RFC 1035