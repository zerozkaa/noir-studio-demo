# NOIR Studio image sources and publication notes

Audit date: 2026-12-19

## Inventory

NOIR Studio is a fictional barbershop website concept. The project contains eight distinct stock photographs, all loaded from the `images.unsplash.com` CDN; there are no local photo files. The original image URLs have been preserved. The photos are illustrative stock assets, and individual model/property release status has not been independently verified. The booking form is a front-end demonstration and does not create real appointments. Gallery thumbnails and their lightbox versions use different size/quality parameters for the same three source images. The lightbox's empty `<img src="">` is populated from those gallery images when opened, so it is not an additional source.

The map is drawn with CSS gradients and shapes. It is not a raster or externally sourced image.

For all eight photos, the photographer and original Unsplash photo page could not be reliably identified from the CDN URL. The CDN host strongly indicates Unsplash delivery, but a CDN URL by itself does not verify the individual photo's listing, contributor, current license record, or releases. No photographer names have been guessed.

| Site use | Source ID | URL used by the project | Photographer | Source/license status and notes |
| --- | --- | --- | --- | --- |
| Hero photograph | `1503951914875-452162b0f3f1` | <https://images.unsplash.com/photo-1503951914875-452162b0f3f1?auto=format&fit=crop&w=1400&q=88> | Unknown | Unsplash CDN. The rendered crop and corrected alt text describe a barber trimming a client's hair near the temple. The client's profile and a barber tattoo are visible; model-release and artwork rights remain unverified. |
| Team portrait - demo profile 01 | `1500648767791-00dcc994a43e` | <https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=700&q=85> | Unknown | Unsplash CDN. Displayed as an illustrative demo profile; the page clarifies this person is not a NOIR Studio employee. Identity, release and endorsement status remain unverified. |
| Team portrait - demo profile 02 | `1534528741775-53994a69daeb` | <https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=700&q=85> | Unknown | Unsplash CDN. Displayed as an illustrative demo profile; the page clarifies this person is not a NOIR Studio employee. Identity, release and endorsement status remain unverified. |
| Team portrait - demo profile 03 | `1506794778202-cad84cf45f1d` | <https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?auto=format&fit=crop&w=700&q=85> | Unknown | Unsplash CDN. Displayed as an illustrative demo profile; the page clarifies this person is not a NOIR Studio employee. Identity, release and endorsement status remain unverified. |
| Gallery 1 - "Texture in motion" | `1621605815971-fbc98d665033` | Thumbnail: <https://images.unsplash.com/photo-1621605815971-fbc98d665033?auto=format&fit=crop&w=1100&q=85><br>Lightbox: <https://images.unsplash.com/photo-1621605815971-fbc98d665033?auto=format&fit=crop&w=1500&q=90> | Unknown | Unsplash CDN. Shows barber tools, clippers and product packaging. Visible product and clipper marks are not independently cleared. |
| Gallery 2 - "A clean line" | `1599351431202-1e0f0137899a` | Thumbnail: <https://images.unsplash.com/photo-1599351431202-1e0f0137899a?auto=format&fit=crop&w=900&q=85><br>Lightbox: <https://images.unsplash.com/photo-1599351431202-1e0f0137899a?auto=format&fit=crop&w=1500&q=90> | Unknown | Unsplash CDN. Shows a barber shaping a bearded client's hairline; lettering appears in the shaved design and the barber has tattoos. Person, mark/artwork and release status remain unverified. |
| Gallery 3 - "A modern classic" | `1622286342621-4bd786c2447c` | Thumbnail: <https://images.unsplash.com/photo-1622286342621-4bd786c2447c?auto=format&fit=crop&w=900&q=85><br>Lightbox: <https://images.unsplash.com/photo-1622286342621-4bd786c2447c?auto=format&fit=crop&w=1300&q=90> | Unknown | Unsplash CDN. Shows a barber cutting a client's hair from behind. No face is prominent in the displayed crop; release status is not verified. |
| About photograph | `1596728325488-58c87691e9af` | <https://images.unsplash.com/photo-1596728325488-58c87691e9af?auto=format&fit=crop&w=1300&q=88> | Unknown | Unsplash CDN. The alt text now describes a barber shaving a reclining client with a straight razor. The client's face and barber tattoos are visible; release and artwork rights remain unverified. |

## License and rights assessment

Unsplash's published license permits broad free use of images obtained from Unsplash, including commercial use, without required attribution. It also excludes compiling images to reproduce a competing image service. See the [Unsplash License](https://unsplash.com/license) and [Unsplash Terms, section 5](https://unsplash.com/terms).

That copyright license does not itself clear every person, trademark, logo, private property, or artwork shown in a photo. Unsplash says additional permission may be needed for recognizable people and other depicted rights, and it does not guarantee the scope of every release. See [Unsplash: Releases and Trademarks](https://help.unsplash.com/en/articles/2612329-releases-and-trademarks) and [Unsplash: identifiable people and brands](https://help.unsplash.com/en/articles/2646379-what-if-there-s-a-brand-or-identifiable-person-depicted-in-an-image-that-i-download).

**This audit does not certify these individual images as legally cleared.** Their CDN URLs do not provide enough information to verify photographer attribution, the original listing, releases, or third-party rights. No obvious brand mark is apparent in the displayed hero crop, but the original uncropped files and every background detail have not been cleared.

## Portfolio and presentation risks

- The three stock portraits remain paired with fictional names and bios, but the team section now includes a clear three-language disclaimer that these are illustrative profiles and the pictured people are not employees. Individual release status remains unverified.
- Hero, team, gallery and About alt text has been corrected to describe the actual displayed photos. Stock-photo subjects, product marks, lettering and tattoos remain subject to the rights checks noted in the inventory.
- Check the full-resolution source photos for visible logos, branded clothing/tools, artwork, and recognizable bystanders before using them in advertising. Their status is not established by this audit.
- The site displays a Riga street address, phone number, email address, opening hours, and location information as fictional demo content. These are not credentials or real business contact details.
- The images are remotely hosted. Their availability and returned crop can change or disappear; local copies should only be made after verifying the applicable image listing and rights.

If the exact source records or releases cannot be obtained, use photos of the actual team with written consent, or select replacements from [Unsplash's barber search](https://unsplash.com/s/photos/barber) or [Pexels' barber search](https://www.pexels.com/search/barber/). Review each individual photo's license and depicted-person/brand restrictions; Pexels also warns against implying endorsement by people or brands in imagery ([Pexels License](https://www.pexels.com/license/)). No replacement has been made.

## Secret scan

Scanned the website source and documentation files for common API-key, password, bearer/access-token, private-key, and AWS access-key patterns. No matches were found. This is a pattern-based scan, not a guarantee against every possible secret format. The visible phone number and email are explicitly marked fictional demo contact details, not credentials.
