<!-- modal-docs: translation failed; English fallback -->

# Troubleshooting card verification

When you add a card to Modal, we run a $0.50 verification charge to validate the card. After the verification process is complete, the amount is refunded to the card.

## What cards does Modal accept?

We accept standard bank-issued debit and credit cards. International payments must be enabled for a transaction from a foreign (non-US) issuer. A card can only be attached to one Modal workspace.

**We do not accept prepaid or virtual cards.**

## Why was my card declined?

The message `Your card was declined` is generic. Double-check that you entered your card details correctly, have sufficient funds, and approved any 3D Secure prompts.

Your card issuer may decline a transaction due to perceived risk. Contact your issuer to check whether they declined the transaction.

If the card issuer has no record of the attempt, please contact Modal Support using the instructions below.

## I am already using this card on another workspace

A card can only be used to verify one workspace. Use a different card to verify another workspace. If you need to separate projects, consider using [environments](https://modal.com/docs/guide/environments) instead.

The following message is shown to everyone at Checkout:

> We don't accept prepaid or virtual cards, and a card can only be used on one Modal account.

Seeing this message doesn't mean your card is already in use on another workspace.

If there are no other options, please reach out to support below.

## Why was I charged if my verification failed?

We do not keep the $0.50 charge that was used to perform the verification. A pending authorization usually disappears rather than showing up as a separate refund. This can take a few days, depending on your card issuer.

## What if I'm still having trouble?

If you are still having trouble, please contact <support@modal.com> from the email address you signed up with. Please include your workspace name, the error message you encountered, and the approximate date and time of your verification attempt, including your time zone.

**Please do not send card information, such as your card number, expiration date, or CVC.**
