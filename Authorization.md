Authorization for the access to resources inside a Solid pod can be done in two ways:

## 1. Web Access Control (WAC)

WAC uses an Access Control List (ACL), generally it has an `.acl` extension, but this doesn't need to be so.

Example:
```ttl
# Root ACL resource for the agent account
@prefix acl: <http://www.w3.org/ns/auth/acl#>.
@prefix foaf: <http://xmlns.com/foaf/0.1/>.

# The homepage is readable by the public
<#public>
    a acl:Authorization;
    acl:agentClass foaf:Agent;
    acl:accessTo <./>;
    acl:mode acl:Read.

# The owner has full access to every resource in their pod.
# Other agents have no access rights,
# unless specifically authorized in other .acl resources.
<#owner>
    a acl:Authorization;
    acl:agent <http://localhost:3000/my-pod/profile/card#me>;
    # Optional owner email, to be used for account recovery:
    acl:agent <mailto:test@example.com>;
    # Set the access to the root storage folder itself
    acl:accessTo <./>;
    # All resources will inherit this authorization, by default
    acl:default <./>;
    # The owner has all of the access modes allowed
    acl:mode
        acl:Read, acl:Write, acl:Control.
```
_([source](https://github.com/CommunitySolidServer/tutorials/blob/main/getting-started.md#access-control-list))_

[spec](https://solid.github.io/web-access-control-spec/)


## 2. Access Control Policy (ACP)

<img src="https://github.com/osoc24/loama/assets/2775701/b7247b23-6f4a-4ff2-98ce-12176fb47452" width="520">

[spec](https://solid.github.io/authorization-panel/acp-specification/)