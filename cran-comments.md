## Resubmission

This resubmission addresses the incoming pretests for version 0.1.3.
The README now links directly to the canonical workspace URL,
<https://psilocybin-research.com/webR>, instead of the permanently redirected
lowercase address. No API or research-data changes were made.

The examples retain the changes requested by Leonore Hochhauser: the short,
local annual-count example is unwrapped, and examples requiring live network
access use \donttest{} with a temporary directory that is removed afterwards.

## Incoming feasibility notes

This is a new submission to CRAN.

The possibly misspelled words are correct technical terms:

* Psilocybin is the research subject represented in the bibliographic catalogue.
* SHA refers to the Secure Hash Algorithm; SHA-256 is used to verify downloads.
* checksums describes the integrity values used for snapshot verification.

## Validation

R 4.6.1 on Linux: R CMD check --as-cran --run-donttest, with remote incoming
checks enabled, completed with no errors or warnings and only the expected
New submission NOTE. Live download examples and PDF/HTML manuals passed;
no invalid or permanently redirected URLs were reported.
