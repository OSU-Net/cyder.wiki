![UNDER CONSTRUCTION](http://www.textfiles.com/underconstruction/ArArea51Shadowlands5031Under-Construction.gif)

## General information

Hosts on the Internet are identified by their IP address. However, it would be impossible for a human to remember the IP addresses of the all the hosts they communicate with on a regular basis. In order for humans to more easily specify hosts, the *domain name system* (*DNS*) enables a *domain name* to be associated with a host. A domain name is a period-delimited list of *labels*, strings of (usually) alphanumeric characters. For instance `www.example.com` is a domain name containing the labels `www`, `example`, and `com`. A *domain* is the abstract object identified by a domain name. A domain name that is associated with a host is often called a *hostname*. Many domain names, like `com` and `org`, are not associated with hosts.

Domains are organized hierarchically in a tree structure. It can be thought of as a reverse [trie](https://en.wikipedia.org/wiki/Trie) organized by label, not character. The *root domain*, commonly denoted `.`, is the root of the tree. All other domains are descendants of the root domain. The name of a child domain is formed by prepending a single label to the name of its parent. Thus, the domain `a.foo` may have children `x.a.foo` and `y.a.foo` but not `foo` or `z.b.foo`. Children of the root domain have one label and are referred to as *top-level domains* (*TLDs*). Examples include `com`, `org`, and `uk`.

Data about a host is contained within *resource records* (in the context of DNS, they're typically just called *records*). A record is associated with a domain and describes some aspect of it. For example, an `A` (address) record contains the IPv4 address of a domain.

A DNS server can be *authoritative* for a collection of domains, which means that it is the official source of information about them. A *zone* is a connected section of the DNS tree under the authority of a single DNS server. A zone begins at an `SOA` (start of authority) record on the topmost domain and ends where other zones start. ***TODO: An image might be helpful here. Google "DNS zone" for now.***

## Cyder and DNS

Most DNS records correspond to a Cyder model with the same name. The exception is `AddressRecord`, which can represent either an `A` or an `AAAA` record.

Cyder's terminology is nonstandard for unknown reasons.

Cyder DNS models that represent DNS records have an `fqdn` field ***FIXME***.

## Further reading

- RFC 1034
- RFC 1035