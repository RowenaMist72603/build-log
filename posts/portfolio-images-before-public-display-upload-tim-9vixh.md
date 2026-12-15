# Portfolio Images Before Public Display: Upload-Time Watermarks and Private OCR

A creator selling work through an e-commerce portfolio needs a public preview that carries a watermark while the source photo stays private. The least complex starting point is to prepare that preview after upload, then publish only after checking it. Treat OCR as a separate decision: extract text at upload if the listing needs it; otherwise wait for a private request.

| Decision | Process after upload | Process on demand |
| --- | --- | --- |
| Watermarked portfolio preview | Prepare and inspect before publication; retain a derivative | Generate when requested; every public response needs the same publication checks |
| OCR for searchable listings | Review extracted text before making the listing searchable | Keep extraction private until someone needs it |
| Rarely accessed source photos | May prepare outputs nobody uses | Avoid preparing unused outputs, but add work to the requesting path |

TL;DR: Use upload-time watermarking for public portfolio previews. Keep originals and raw OCR private. Choose upload-time OCR only when text is needed to publish or search the listing; choose on-demand OCR for occasional private extraction. The API should expose a published derivative identifier, with no original URL in the public response.

That split fits a one-person SaaS: outsource the undifferentiated image and text processing, keep the publication rule in your application, and ship weekly without making each feature responsible for deciding which asset is safe to display.

## How should an API watermark portfolio images before public display?

Start with exposure. A watermark is a visible treatment, so make authorization a separate requirement. For this design, public access belongs to an approved derivative. Retrieving a master requires an authenticated owner check, even if the requester knows its identifier. A public thumbnail, listing response, and download action should all resolve through the same publication decision.

Keep masters private.

The interesting edge is text.

Consider an illustrative listing for a handmade print. The creator uploads a photo containing the artwork, a handwritten inventory label, and a shipping slip near the edge. The public preview can crop out the slip while OCR still runs on the full source. Publishing that extracted text as search metadata would contradict the visible preview's boundary. This is a proposed test fixture, not an observed incident or an extraction benchmark.

Define the intended extraction region before choosing when to run OCR. If shoppers need text printed on the artwork, extract from the approved region and review that text before indexing it. If the seller needs inventory details, put the result in an owner-only field. Keep the two uses separate in storage and in response types, so a future listing feature cannot accidentally serialize the raw result into a public page.

For the weekly shipping decision, ask which output contributes to the next purchase: an approved preview, searchable product text, or a private inventory aid. Each has a different audience. Running one background job does not justify publishing all of its outputs.

## Which work belongs before publication?

The second criterion is whether an output is required to make a listing usable. A portfolio entry needs a displayable preview. That makes upload-time watermarking the default here. A searchable catalog may also need approved OCR text, while a visual gallery may need none.

Keep that distinction explicit.

Use 2 independent state fields in the proposed record: preview readiness and private OCR readiness. Publication depends on the first. Add approved search text as a publication requirement only for listings whose search behavior needs it. Otherwise, an OCR retry would delay an image listing for no customer-facing reason. The reverse dependency is just as troublesome: successful extraction should never authorize an image for public display.

Record the source revision and the rendering policy with each derivative. An illustrative policy might request a 1,600-pixel longest edge, a visible watermark, and a specific output format; those are application settings to validate against actual portfolio images, not universal quality thresholds. The image-format guide in References is useful for choosing a format with the browser support and transparency characteristics the preview requires.

Replacing a source starts a new revision. Decide whether the previous approved preview remains public during processing or whether replacement immediately unpublishes the listing. Either policy can be sensible, but implement it as a deliberate state transition. A failed replacement must not make a private source the fallback image.

Measure the trade through revenue per hour: how much owner time goes into publishing useful listings, resolving stuck jobs, and reviewing extracted text? That is a planning lens, not a measured return. Preparing every possible output at upload adds review and retention work; deferring a required preview adds work to the visitor's request. Choose the smaller operational burden for the actual listing flow.

## A publication function with one public output

Keep the processing adapter replaceable. The focused TypeScript example below describes an application contract, not a commercial API. Its adapter must produce a watermarked candidate in private storage. A separate inspection step approves it; the database adapter commits only if the source revision and rendering policy still match.

```ts
type Work = {
  listingId: string;
  revision: string;
  policy: string;
  privateSourceId: string;
};

type Preview = {
  privateAssetId: string;
  revision: string;
  policy: string;
};

type PublicListing = {
  listingId: string;
  previewId: string;
};

interface Dependencies {
  renderWatermarked(work: Work): Promise<Preview>;
  approvePreview(preview: Preview): Promise<boolean>;
  commitIfCurrent(input: {
    listingId: string;
    expectedRevision: string;
    expectedPolicy: string;
    approvedPrivateAssetId: string;
  }): Promise<PublicListing | null>;
}

async function publishPreview(
  work: Work,
  deps: Dependencies
): Promise<PublicListing | null> {
  const candidate = await deps.renderWatermarked(work);

  if (
    candidate.revision !== work.revision ||
    candidate.policy !== work.policy
  ) {
    throw new Error("Preview does not match the requested rendering");
  }

  if (!(await deps.approvePreview(candidate))) {
    return null;
  }

  return deps.commitIfCurrent({
    listingId: work.listingId,
    expectedRevision: work.revision,
    expectedPolicy: work.policy,
    approvedPrivateAssetId: candidate.privateAssetId,
  });
}
```

The contract needs real enforcement underneath it. Make `commitIfCurrent` an atomic comparison and publication step, so an older job cannot publish after a newer source replaces it. Give retries a stable identity derived from the listing, source revision, and policy. A duplicate delivery should resolve to the same publication outcome. Unreferenced candidates need a cleanup policy.

The returned `previewId` is a reference for public delivery of the approved derivative. It is not an access token for the source. The delivery handler must check that the reference still belongs to a published listing; keeping URLs out of this function does not implement that check by itself. Keep OCR outside this function. A private extraction job can save text under the same source revision, then submit a distinct, reviewed field for public search. If search text is mandatory, extend the atomic publication condition to require its approval too. Do not slip that condition into a UI component.

## When is on-demand processing the better choice?

The main limitation of upload-time processing is that it prepares outputs before anyone needs them. It isn't suitable for every archive. The trade-off favors on-demand extraction when access is rare and waiting is acceptable.

On-demand OCR is the better fit for an owner who occasionally opens an archived product photo to recover its inventory label. There is no reason in that workflow to extract every upload before the owner asks. Persist a completed result by source revision if repeated private requests should reuse it, and make pending extraction visible in the owner workflow.

On-demand watermarking has a narrower place here: rarely viewed portfolios with a delivery path that can prepare, inspect, and retain a derivative before returning it. It trades unused preparation for request-path coordination. If you choose it, define what the visitor sees while the preview is pending. Keep the source private throughout that wait.

Don't bypass approval.

For public listings, retain the upload-time default until observed access patterns justify the extra coordination.

## Test the boundary before adding more formats

Make the exposure policy executable. Test an anonymous request using a known source identifier, a job finishing after source replacement, two deliveries of the same job, and a preview that fails inspection. Add the shipping-slip fixture to verify that private OCR stays out of public listing and search responses. These cases check the application's promise rather than merely checking that an image processor returned bytes.

During deployment, version the rendering policy and process a small review set before moving new listings to it. Track time from upload to approved preview, failed approvals, pending jobs, and OCR results awaiting review. Log identifiers and revisions instead of raw photos or extracted text. Decide separately how public delivery and caches handle withdrawal, then test that behavior through the actual serving path.

A weekly release should have one clear completion rule: a shopper receives an approved preview, and any text exposed beside it has its own publication decision. Add private extraction when a concrete seller task needs it.

## References

The image-format guide supports format selection. The processing timings, publication states, example dimensions, and adapter contracts above are proposed application design choices.

## Further reading

- https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types
