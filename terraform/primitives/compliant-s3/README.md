# compliant-s3

This module enforces SC-28, AU-3, AU-6, CM-6, AC-3 on a single S3 bucket. The primary bucket is AES-256 encrypted at rest (SC-28), versioned and stamped with the four required compliance tags through provider `default_tags` (CM-6), closed to the public by all four public-access-block flags (AC-3), and writes server access logs (AU-3) to a separate, equally locked-down log bucket where they can be reviewed (AU-6). Evidence from a real deploy is in `evidence/lab-2-3/`.
