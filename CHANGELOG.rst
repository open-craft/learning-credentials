Change Log
##########

..
   All enhancements and patches to learning_credentials will be documented
   in this file.  It adheres to the structure of https://keepachangelog.com/ ,
   but in reStructuredText instead of Markdown (for ease of incorporation into
   Sphinx documentation and the PyPI description).

   This project adheres to Semantic Versioning (https://semver.org/).

.. There should always be an "Unreleased" section for changes pending release.

Unreleased
**********

*

0.7.0 - 2026-12-15
******************

Removed
=======

* Redundant ``credential_type`` and ``learning_context_key`` fields from the ``Credential`` model. Use
  ``configuration.credential_type`` and ``configuration.learning_context_key`` instead.

0.6.0 - 2026-11-16
******************

Added
=====

* ``links`` option for PDF credentials. Its keys can be used as placeholders in text elements to render clickable links.

Fixed
=====

* Placeholder values in PDF text elements are no longer processed for escaped braces (``{{`` and ``}}``).

0.5.5 - 2026-11-11
******************

Fixed
=====

* Missing text (e.g., name, context, date) in encrypted PDF credentials generated with ``pypdf>=7.0.0``. The merged
  content streams are now serialized before encryption, so the overlay is no longer saved as an empty stream.

0.5.4 - 2026-11-10
******************

Fixed
=====

* PDF credential generation with ``pypdf>=7.0.0``. The overlay is now merged into the page after it is attached to
  the ``PdfWriter``, because merging into a page that is not attached to a writer is no longer supported.

0.5.3 - 2026-08-11
******************

Fixed
=====

* The ``is_generation_enabled`` field of the credential eligibility endpoint is now based on the ``expires`` field of
  the periodic task, when it is set. The ``enabled`` flag is updated by Celery Beat (e.g., it disables expired and
  already executed one-off tasks), so it does not reliably reflect the intended configuration.

0.5.2 - 2026-08-11
******************

Changed
=======

* The ``CredentialAdmin`` list view is now ordered by the ``created`` timestamp in descending order (most recent first).

Removed
=======

* ``CredentialAdmin`` and ``CredentialConfigurationAdmin`` list views no longer allow filtering by the ``learning_context_key``.

0.5.1 - 2026-03-17
******************

Added
=====

* Credential eligibility check endpoint (``GET /api/learning_credentials/v1/eligibility/<learning_context_key>/``)
  with detailed progress information.

Changed
=======

* Processor functions now return ``dict[int, dict[str, Any]]`` with detailed eligibility information instead of ``list[int]`` of eligible user IDs.
* Processor functions now accept an optional ``user_id`` parameter for single-user eligibility checks.

0.5.0 - 2026-01-29
******************

Added
=====

* Credential validation and invalidation system with ``INVALIDATED`` status.
* ``verify_uuid`` field on credentials — a separate UUID used for third-party verification, distinct from the primary key.
* ``invalidated_at`` timestamp and ``invalidation_reason`` fields on the ``Credential`` model.
* ``learning_context_name`` cached field on credentials for use in validation display.
* Public API endpoint (``/api/learning_credentials/v1/metadata/<uuid>/``) to retrieve credential metadata by verification UUID.
* "Reissue credential" admin action that invalidates the current credential and generates a new one.
* ``{verify_uuid}`` placeholder support in PDF text elements.
* Admin test suite (``test_admin.py``) and included it in test coverage.

Changed
=======

* Replaced ``user_id`` (IntegerField) with a ``user`` ForeignKey to the User model.
* Added ``configuration`` ForeignKey on ``Credential`` linking to ``CredentialConfiguration``, replacing ``credential_type`` and ``learning_context_key`` lookups.
* Simplified ``generate_pdf_credential()`` signature to accept a ``Credential`` object instead of separate parameters.
* Changed the PDF output directory from hardcoded ``external_certificates/`` to the configurable ``LEARNING_CREDENTIALS_OUTPUT_DIR`` setting.
* Credential issue date on PDFs now uses the credential's creation date instead of the current time.
* ``get_localized_credential_date()`` now accepts an explicit ``datetime`` parameter.
* Disabled add and delete permissions for credentials in the Django admin.

0.4.0 - 2026-01-28
******************

Added
=====

* New ``text_elements`` format for PDF credential generation with flexible text positioning and placeholder support.
* Support for custom text elements with ``{name}``, ``{context_name}``, and ``{issue_date}`` placeholders.
* Global ``defaults`` configuration for font, color, and character spacing.

Modified
========

* Migrated generator options from flat format (``name_y``, ``context_name_color``, etc.) to structured ``text_elements`` format.

0.3.1 - 2025-12-15
******************

Added
=====

* Support for defining the course name using the ``cert_name_long`` field (in Studio's Advanced Settings).
* Support for specifying individual fonts for PDF text elements.
* Support for \n in learning context names in PDF certificates.
* Options for uppercase name and issue date in PDF certificates.
* Option for defining character spacing for issue date in PDF certificates.
* Option for defining the horizontal offset of the issue date from its centered position (``issue_date_x``).

Modified
========

* Replaced ``template_two_lines`` with ``template_multiline``.

0.3.0 - 2025-09-17
******************

Added
=====

* REST API endpoint to check if credentials are configured for a learning context.

0.2.4 - 2025-09-07

Added
=====

* Option to customize the learner's name size on the PDF certificate.

0.2.3 - 2025-08-18

Modified
========

* Certificate email template wording.

0.2.2 - 2025-08-05

Added
=====

* Step-specific options support for Learning Path credentials.

Removed
=======

* Legacy `openedx_certificates` app.

0.2.1 – 2025-05-05
******************

Fixed
=====

* Check enrollment status before issuing Learning Path credentials.

0.2.0 – 2025-04-03
******************

Added
=====

* Learning Paths support.


0.1.0 – 2025-01-29
******************

Added
=====

* Initial implementation of the certificates app.
