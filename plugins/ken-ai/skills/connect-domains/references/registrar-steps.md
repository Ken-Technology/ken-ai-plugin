# Changing nameservers at a registrar

Connecting a domain you own means changing its nameservers at the registrar where it is registered. Nothing is transferred: the domain, its renewal and its billing stay there. Pick the section by the preview row's `registrar.guide` key. Menu names move around; look for "nameservers" or "DNS servers" on the domain's page.

Every registrar follows the same pattern:

1. Sign in at the registrar and open the domain.
2. Find its nameservers and choose custom (your own) nameservers.
3. Replace every nameserver with the pair from the import, exactly as shown, and delete any extra ones.
4. Save. DNS can take minutes to hours to update. Then check the nameservers.

The nameservers are per domain. Copy them from the import result, never from memory or from another domain.

## godaddy

Domain Portfolio, the domain, DNS, Nameservers, "I'll use my own nameservers", paste the pair, Save.

## namecheap

Domain List, Manage next to the domain, the Nameservers dropdown set to Custom DNS, paste the pair, and click the green check to save.

## porkbun

Domain Management, the domain's Details, Nameservers, Edit, replace them with the pair, Save Nameservers.

## squarespace

Domains, the domain, DNS, Domain Nameservers, Use Custom Nameservers, paste the pair.

## google

Google Domains moved to Squarespace. Sign in to Squarespace Domains with the same Google account, then follow the squarespace steps.

## ionos

Domains & SSL, the gear next to the domain, Name Server, Use Custom Name Servers, paste the pair.

## ovh

Web Cloud, Domain names, the domain, DNS servers, Modify DNS servers, paste the pair, Apply configuration.

## gandi

Domain, the domain, Nameservers, Change, External, paste the pair.

## hover

The domain, Overview, Nameservers, Edit, paste the pair, Save nameservers.

## namecom

My Domains, the domain, Manage Nameservers, Delete All, Add the pair, Save Changes.

## dynadot

My Domains, Manage Domains, tick the domain, Action, DNS Settings, Name Servers, paste the pair.

## enom

Domains, My Domains, the domain, DNS Server Settings, Custom, paste the pair.

## networksolutions

Domains, the domain, Manage, Nameservers, Edit, paste the pair.

## cloudflare

A domain registered at Cloudflare Registrar must keep Cloudflare's nameservers, so it cannot be connected. Do not suggest a transfer out: recommend buying a new domain (`domain-selection`).

## other

The registrar is not one of the above, or the lookup failed. Ask the user which registrar the domain is with, and give the pattern above. If the registrar offers no custom nameservers, the domain cannot be connected: recommend buying a new domain (`domain-selection`).
