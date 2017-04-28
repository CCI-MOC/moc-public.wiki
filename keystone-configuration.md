UP <https://github.com/CCI-MOC/moc-public/wiki/OpenShift>

Ref: <https://docs.openshift.com/enterprise/3.1/install_config/configuring_authentication.html>


1) Default oauthConfig:

    oauthConfig:
      assetPublicURL: https://128.31.22.40:8443/console/
      grantConfig:
        method: auto
      identityProviders:
      - challenge: true
        login: true
        mappingMethod: claim
        name: deny_all
        provider:
          apiVersion: v1
          kind: DenyAllPasswordIdentityProvider

Changed To:

    oauthConfig:
      assetPublicURL: https://128.31.22.40:8443/console/
      grantConfig:
        method: auto
      identityProviders:
      - name: keystone_provider
        challenge: true
        login: true
        mappingMethod: claim
        provider:
          apiVersion: <api version>
          url: <Keystone URL>
          kind: KeystonePasswordIdentityProvider
          domainName: <default domain name>
          