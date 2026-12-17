# Awesome AWS IAM Privilege Escalation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of tools, labs, research, and references for finding, understanding, and fixing privilege escalation paths in AWS IAM.

Privilege escalation in AWS is usually a chain of IAM permissions rather than a single flaw. One policy can look fine in a review and still be one hop in a path that reaches administrator access or sensitive data. The resources below help you map those paths, practice them, and close them.

Maintained by [Pathbreak](https://pathbreak.io). Entries marked (Pathbreak) are maintained by Pathbreak; every other entry is independent and is described in its own terms. Contributions are welcome, see [Contributing](#contributing).

## Contents

- [Path catalogs and references](#path-catalogs-and-references)
- [Graph and reachability analysis](#graph-and-reachability-analysis)
- [Policy and permission analysis](#policy-and-permission-analysis)
- [Enumeration and exploitation](#enumeration-and-exploitation)
- [Labs and practice environments](#labs-and-practice-environments)
- [Detection and prevention](#detection-and-prevention)
- [Reading and research](#reading-and-research)
- [Contributing](#contributing)

## Path catalogs and references

Catalogs of known AWS IAM privilege escalation techniques and the permissions each one needs.

- [pathfinding.cloud](https://pathfinding.cloud) ([source](https://github.com/DataDog/pathfinding.cloud)) - A community library from Datadog Security Labs documenting AWS IAM privilege escalation paths, each with the required permissions, exploitation steps, and a recommendation.
- [AWS Privilege Escalation Map](https://pathbreak.io/aws-privilege-escalation-map) (Pathbreak) - A reference of AWS IAM privilege escalation and lateral movement primitives, each with the permission involved, the chain, the detection events, and the change that breaks it.
- [AWS IAM Privilege Escalation Methods and Mitigation](https://rhinosecuritylabs.com/aws/aws-privilege-escalation-methods-mitigation/) - The original Rhino Security Labs research by Spencer Gietzen cataloging the first set of IAM privilege escalation methods.
- [HackTricks Cloud: AWS privilege escalation](https://cloud.hacktricks.wiki/en/pentesting-cloud/aws-security/aws-privilege-escalation/index.html) - A community wiki of AWS privilege escalation techniques grouped by service.
- [Hacking the Cloud: IAM privilege escalation](https://hackingthe.cloud/aws/exploitation/iam_privilege_escalation/) - A community guide to IAM privilege escalation on AWS with exploitation notes.

## Graph and reachability analysis

Tools that build a graph of principals and resources and report which identities can reach higher privilege.

- [PMapper](https://github.com/nccgroup/PMapper) - A tool and library from NCC Group that builds a graph of IAM principals and reports which ones can escalate privileges, including through the account's policies and SCPs.
- [awspx](https://github.com/ReversecLabs/awspx) - A graph-based tool from Reversec (formerly WithSecure) for visualizing effective access and resource relationships in AWS, backed by a Neo4j database.
- [BloodHound Community Edition](https://github.com/SpecterOps/BloodHound) - The SpecterOps attack-path graph platform, which supports AWS through OpenGraph.
- [AWSHound](https://github.com/AWSHound/AWSHound) - An open source collector that gathers AWS IAM data into a BloodHound OpenGraph for attack-path analysis.
- [Cartography](https://github.com/cartography-cncf/cartography) - A tool that consolidates infrastructure assets and their relationships, including AWS IAM, into a Neo4j graph you can query.
- [Prowler](https://github.com/prowler-cloud/prowler) - An open source security tool for AWS and other clouds; its Attack Paths feature builds a graph with Cartography and ships queries for privilege escalation, including paths drawn from pathfinding.cloud.

## Policy and permission analysis

Tools that read IAM policies and flag the permissions, or combinations of permissions, that allow escalation.

- [Cloudsplaining](https://github.com/salesforce/cloudsplaining) - An IAM assessment tool from Salesforce that identifies risky permissions in AWS policies and produces an HTML report.
- [pathbreak-audit](https://github.com/pathbreak-io/pathbreak-audit) (Pathbreak) - A read-only CLI that reads the policies attached to each role and user and lists the principals holding permissions, or combinations of permissions, that allow privilege escalation, with a suggested fix for each.
- [Parliament](https://github.com/duo-labs/parliament) - An IAM policy linting library from Duo Labs that reviews policies for errors and overly broad grants.
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) - The AWS native service that reports external and unused access, validates policies, and generates least-privilege policies from CloudTrail activity.

## Enumeration and exploitation

Tools for enumerating permissions and running the escalation steps in testing.

- [Pacu](https://github.com/RhinoSecurityLabs/pacu) - An AWS exploitation framework from Rhino Security Labs; its `iam__privesc_scan` module tests the principal it runs as for privilege escalation paths.
- [CloudFox](https://github.com/BishopFox/cloudfox) - A command line tool from Bishop Fox that helps find exploitable attack paths in cloud infrastructure, including IAM.
- [enumerate-iam](https://github.com/andresriancho/enumerate-iam) - A tool that enumerates the permissions associated with a set of AWS keys by calling APIs and recording which succeed.
- [ScoutSuite](https://github.com/nccgroup/ScoutSuite) - A multi-cloud auditing tool from NCC Group that collects configuration, including IAM, and produces an HTML report of findings.

## Labs and practice environments

Deliberately vulnerable AWS environments for practicing privilege escalation in an account you control.

- [IAM Vulnerable](https://github.com/BishopFox/iam-vulnerable) - Terraform from Bishop Fox that deploys vulnerable IAM resources into your own AWS account so you can practice individual privilege escalation paths.
- [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) - A "vulnerable by design" AWS deployment tool from Rhino Security Labs with scenarios that include IAM privilege escalation.
- [AWSGoat](https://github.com/ine-labs/AWSGoat) - A vulnerable by design AWS infrastructure from INE Labs that covers common web and cloud attack scenarios, including IAM.

## Detection and prevention

AWS native controls and signals for catching and blocking privilege escalation.

- [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) - The AWS service that records management and data events, including the IAM and STS calls used in escalation chains.
- [Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) - An AWS Organizations control that caps the maximum permissions for member accounts and can deny specific escalation steps.
- [Permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html) - An IAM feature that sets the maximum permissions an identity-based policy can grant to a user or role.
- [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) - The AWS reference for how a request is allowed or denied across identity, resource, SCP, and boundary policies.

## Reading and research

- [Privilege Escalation in AWS: IAM Vulnerable](https://bishopfox.com/blog/privilege-escalation-in-aws) - Bishop Fox research by Seth Art that walks through IAM privilege escalation paths and introduces the IAM Vulnerable lab.
- [Attack path analysis vs validation in AWS](https://pathbreak.io/blog/attack-path-analysis-vs-validation) (Pathbreak) - An explainer on the difference between listing candidate attack paths from configuration and validating which ones resolve against the real IAM authorization.
- [pathbreak-audit coverage of the pathfinding.cloud catalog](https://pathbreak.io/blog/pathbreak-audit-pathfinding-coverage) (Pathbreak) - A benchmark of which pathfinding.cloud paths a default pathbreak-audit run flags, including the misses.

## Contributing

Pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. The basics: one entry per line, a factual one-sentence description in the project's own terms, alphabetical or logical order within a section, and a working link. Vendor-maintained entries must disclose the maintainer.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work. See [LICENSE](LICENSE).
