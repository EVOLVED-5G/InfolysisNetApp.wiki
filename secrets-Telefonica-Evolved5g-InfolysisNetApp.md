# Scan of secrets: Telefonica/Evolved5g-InfolysisNetApp

***

## Summary

| Rule | Number of secrets leaked |
|---|---|
| Dominios expuestos | 9 |
| Possible WP-config files | 1 |

***



## Passwords detected in commit history
| Severity |  Description | Match | File | Commit message | Author | Date |
|---|---|---|---|---|---|---|
|medium|Possible WP-config files|define ('DB_HOSTNAME', 'localhost'|[configui/config.php](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/blob/34181b4d48afa48dae62d077063213e2b23c3ccd/configui/config.php#L3-L3)|[First version](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/commit/34181b4d48afa48dae62d077063213e2b23c3ccd)|Alejandro Molina|2022-05-24 16:38|
|low|Dominios expuestos|FROM dockerhub.hi.inet|[iac/slave/Dockerfile](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/blob/34181b4d48afa48dae62d077063213e2b23c3ccd/iac/slave/Dockerfile#L4-L4)|[First version](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/commit/34181b4d48afa48dae62d077063213e2b23c3ccd)|Alejandro Molina|2022-05-24 16:38|
|low|Dominios expuestos|te --quiet https://artifactory.hi.inet|[iac/slave/Dockerfile](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/blob/34181b4d48afa48dae62d077063213e2b23c3ccd/iac/slave/Dockerfile#L77-L77)|[First version](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/commit/34181b4d48afa48dae62d077063213e2b23c3ccd)|Alejandro Molina|2022-05-24 16:38|
|low|Dominios expuestos|      image = "dockerhub.hi.inet|[iac/terraform/main.tf](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/blob/34181b4d48afa48dae62d077063213e2b23c3ccd/iac/terraform/main.tf#L12-L12)|[First version](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/commit/34181b4d48afa48dae62d077063213e2b23c3ccd)|Alejandro Molina|2022-05-24 16:38|
|low|Dominios expuestos|ACTORY_CREDENTIALS}" dockerhub.hi.inet|[pac/Jenkins-build.groovy](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/blob/34181b4d48afa48dae62d077063213e2b23c3ccd/pac/Jenkins-build.groovy#L43-L43)|[First version](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/commit/34181b4d48afa48dae62d077063213e2b23c3ccd)|Alejandro Molina|2022-05-24 16:38|
|low|Dominios expuestos|lved-5g/dummy-netapp dockerhub.hi.inet|[pac/Jenkins-build.groovy](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/blob/34181b4d48afa48dae62d077063213e2b23c3ccd/pac/Jenkins-build.groovy#L44-L44)|[First version](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/commit/34181b4d48afa48dae62d077063213e2b23c3ccd)|Alejandro Molina|2022-05-24 16:38|
|low|Dominios expuestos|lved-5g/dummy-netapp dockerhub.hi.inet|[pac/Jenkins-build.groovy](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/blob/34181b4d48afa48dae62d077063213e2b23c3ccd/pac/Jenkins-build.groovy#L45-L45)|[First version](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/commit/34181b4d48afa48dae62d077063213e2b23c3ccd)|Alejandro Molina|2022-05-24 16:38|
|low|Dominios expuestos|mage push --all-tags dockerhub.hi.inet|[pac/Jenkins-build.groovy](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/blob/34181b4d48afa48dae62d077063213e2b23c3ccd/pac/Jenkins-build.groovy#L46-L46)|[First version](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/commit/34181b4d48afa48dae62d077063213e2b23c3ccd)|Alejandro Molina|2022-05-24 16:38|
|low|Dominios expuestos|FT_URL= 'https://openshift-epg.hi.inet|[pac/Jenkins-deploy.groovy](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/blob/34181b4d48afa48dae62d077063213e2b23c3ccd/pac/Jenkins-deploy.groovy#L13-L13)|[First version](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/commit/34181b4d48afa48dae62d077063213e2b23c3ccd)|Alejandro Molina|2022-05-24 16:38|
|low|Dominios expuestos|FT_URL= 'https://openshift-epg.hi.inet|[pac/Jenkins-destroy.groovy](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/blob/34181b4d48afa48dae62d077063213e2b23c3ccd/pac/Jenkins-destroy.groovy#L13-L13)|[First version](https://github.com/Telefonica/Evolved5g-InfolysisNetApp/commit/34181b4d48afa48dae62d077063213e2b23c3ccd)|Alejandro Molina|2022-05-24 16:38|
***
Date: 2022-07-05


