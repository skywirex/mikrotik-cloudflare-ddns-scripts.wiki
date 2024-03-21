Get hostId command

```
curl --request GET \
  --url https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer {token}' | jq
```

Reference:

https://vectops.com/post/2023/configure-mikrotik-with-cloudflare-ddns/

https://developers.cloudflare.com/api/operations/dns-records-for-a-zone-list-dns-records