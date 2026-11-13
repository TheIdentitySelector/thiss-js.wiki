The objective is to allow SPs to provide extra metadata to add non-fedetated IdPs and remove federated IdPs from the list of IdPs offered to their users.

The proposal is that SPs that want to provide extra metadata will publish it as a static JSON document in one endpoint of theirs.

The schema for this JSON document might be something like (the names for the keys are just as example):

```json
{
    filtering-in: {
        non-federated-idp1: {
            name: <some name>,
            entityID: <some entityID>,
            ...
        },
        ...
    },
    filtering-out: {
        allowed-idps: [<list of entityIDs of allowed IdPs>],
        ...
    }
}
```
So in filtering-in the SP provides the discojson metadata for their non-federated IdPs, and in filtering-out.allowed-idps the SP provides a list of entityIDs of federated IdPs that are allowed to give access to the service.

Then we might also allow other keys under filtering-out, to allow SPs to filter out based on other criteria than just a list of allowed IdPs - such as registration authority, metadata source, entity attributes, etc.

This JSON document would be used in 2 SeamlessAccess controlled elements:

In the standard button, we would need to know the filtering-in info to check whether persisted entities apply to the current SP; So the SP would be able to instantiate the standard button with an extra_md parameter pointing to the endpoint serving the JSON document.

In the discovery page, we would need the same info as in the standard button. This info would possibly not fit in a query param, so to this end, the discovery page would accept an extra-md query parameter in its URL pointing to the extra metadata JSON endpoint, which it would retrieve.

If a standard button is configured with an extra_md parameter, and needs to direct the user to the discovery page, it will include the parameter in the DS URL.

The queries from the DS to the thiss-mdq MDQ service would have to carry the filtering info to the MDQ service. These are GET requests so the full extra metadata info would possibly not fit in a query param. Thus the queries would have a query param extra-md pointing to the extra metadata endpoint published by the SP. The MDQ service would retrieve the extra metadata and serve the queries accordingly. To limit the MDQ service queries for extra metadata endpoints, the JSON document schema might include a "valid until" key so that they can be cached.