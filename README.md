# cloudflare-web3-gateway
Creates/Updates dnslink for a web3 gateway

## Example

```yml
- name: Update DNS Link via Cloudflare
  id: cloudflare-dnslink
  uses: abhimarshal1/cloudflare-web3-gateway
  with:
    token: ${{ secrets.CLOUDFLARE_TOKEN }}
    zone: ${{ secrets.CLOUDFLARE_ZONE }}
    hostname: 'ipfs.example.com'
    dnslink: 'ipns/ipns.example.com' # you can also use 'ipfs/Qm....../'
```

Note: Please make sure the token has all the necessary permissions (Zone DNS and web3).

## Runtime

The action runs on Node.js 20 (`runs.using: node20` in `action.yml`). It executes the committed bundle `dist/index.js`; there is no build script in this repository, so the bundle was not regenerated for the runtime change. The bundle includes its dependencies (`@actions/core`, `@actions/github`, `axios`). Releases tagged before this change (up to `v1.4`) still declare `node16`.
