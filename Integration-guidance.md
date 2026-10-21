# Integration guidance

This guidance covers ODPAPI integration and standard operational precautions.
It does not define a complete security profile or replace a provider's current
integration documentation.

- Use HTTPS for deployed integrations.
- Authenticate every request using the agreed HTTP authentication mechanism.
- Keep credentials in a secure runtime configuration. Never commit test or
  production credentials or tokens.
- Agree with the provider on library GUID scope and mapping; the protocol does
  not make provider-encoded GUIDs globally meaningful.
- Preserve request sequence numbers when correlating per-object results.
- Handle the common result separately from each object's operation status.
- Use a provider-controlled test endpoint and test account for integration
  checks. Do not load captured production responses as public sample data.

Agree on provider-specific test access and usage terms directly with the
relevant provider. Those terms are separate from the ODPAPI project license.
