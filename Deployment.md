<!--
    IMPORTANT: Please keep any changes to this page in sync with the
    appropriate section of the README.md file.
-->

## Requirements

- Managed Mac computers must:
    - be enrolled in an MDM
    - run macOS Ventura 13.3 or later*
- The MDM must:
    - support Bootstrap Token escrow
    - be capable of installing packages**

\* while the authorization plugin itself requires only macOS Mojave 10.14.4 or later, Bootstrap Token validation depends on functionality introduced in macOS 13.3.  
\** the ability to run scripts is optional, but may be useful for deactivating, reactivating, or uninstalling the authorization plugin on demand.

---

## Deployment

1. Use your MDM to **install the [latest Bootstrap Buddy installer package](https://github.com/Inetum-Poland/bootstrap-buddy/releases/latest)** on your Mac computers.

    While you can install it on all machines, it is recommended to limit deployment to those requiring Bootstrap Token escrow.

That’s it! The next time a Volume Owner logs into the Mac, a new Bootstrap Token will be escrowed to your MDM.
