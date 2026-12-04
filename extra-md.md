# Extra metadata provided by SPs to refine the list of IdPs it offers to their users

The objective of this proposal is to allow SPs to provide extra metadata to add non-fedetated IdPs and remove federated IdPs from the list of IdPs offered to their users.

To this end, SPs that want to provide extra metadata will publish it as a static JSON document.

The schema for this JSON document might be something like this (the names for the keys are just as example):

```json
{
    filter-in: {
        non-federated-idp1: {
            name: <some name>,
            entityID: <some entityID>,
            ...
        },
        ...
    },
    filter-out: {
        ...
    }
}
```

## Filtering in.

For filtering-in non-federated IdPs, the SP provides the discojson metadata for those IdPs, one discojson object per IdP, keyed by some unique identifier. For the discojson schema, see [the thiss-ds documentation](https://thiss-ds-js.readthedocs.io/en/latest/usage.html#metadata-json-schema).

There are 2 sides in SeamlessAccess that will need to access this data: The standard button, and the discovery page.

In the standard button, we would need to know the filtering-in info to check whether persisted entities apply to the current SP; So the SP would be able to instantiate the standard button with an `extra_md` parameter pointing to the endpoint serving the JSON document. The button would retrieve the document, and only show non-federated persisted entities if their entityID is present in the `extra_md['filter-in']` objects.

In order to distinguish whether persisted entities come from the federated sources, or from extra metadata provided by the SP, the shema used to store the persisted entities will just have 2 keys, one `entityID` with the entityID of the selected IdP, and another `extra-md`, with a `true` value, indicating that the IdP does not come from the federated sources.

In the discovery page, we would need the same info as in the standard button, for the same purposes. This info would possibly not fit in a query param, so to this end, the discovery page would accept an `extra-md` query parameter in its URL pointing to the extra metadata JSON endpoint, which it would retrieve.

If a standard button, or any other component, is configured with an extra_md parameter, and needs to direct the user to the discovery page, it will include the `extra-md` parameter in the DS URL.

In addition in the discovery page we will need the metadata for all the IdPs filtered in by the SP. This list will be provided to the end users, so they will be able to choose one of the filtered in IdPs. This list will be shown in the search interface, and will only be shown while no search has been performed. Once the user has been presented with the list, and has chosen to look for another IdP among the federated choices, the list of filtered in IdPs will disapear. Only once all search terms are removed will the list of filtered in IdPs be shown again.

## Filtering out.

Service providers may want to only allow their users to choose from a limited subset of all the federated IdPs available at SeamlessAccess. There may be many criteria to define these subsets.

SPs may explicitely provide the subset, as a list of allowed IdPs.

SPs may match the values of any of the properties in the entities JSON schema (such as registration authority, metadata source, entity attributes, etc), to define subsets that match or don't match those values.

SPs can combine in any way subsets defined in any of the above ways.

The filtering-out info would be used in the browser, in the discovery page, in the search interface. If it has been called with an `extra-md` parameter, the discovery page, on load, will retrieve the extra metadata from the provided endpoint. Then, when an end user enters free text in the search interface, and the page queries the MDQ service with it, and receives from the MDQ service a list of IdPs that include the text provided by the end user, the page will use the criteria in `extra-md['filter-out']` to reduce the received list to those entities that fit the criteria.

The schema for the `filter-out` metadata is left open for the moment. There was a proposal for setting this extra-md info in the metadata published byt the SPs in their federations, [Metadata Extension Schema for SAML V2.0 Trust Information 1.0](https://docs.google.com/document/d/1mJ9n-JnuAkQWdn1Efs_FHJyEMeiFWalRsazEWvn8DLU/edit?tab=t.0#heading=h.5xe7ovxq5nbf), which shows what can be achieved in this sense.
