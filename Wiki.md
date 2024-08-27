
# Centrally Controlled IPSec (CCIPS)

The CCIPS goes beyond the classical point-to-point IPsec setup and provides a centralized architectural solution to control multiple IPsec endpoints or gateways. The CCIPS is composed by a controller and two or more agents, deployed where the IPsec tunnel is established. In this IKE-less case, the RFC specifies a procedure on the re-keying process that is handled by the controller, when requested by the nodes.

On one side, the CCIPS controller architecture relies on a REST API as the central component to provide the NBI and establish sessions with the agents using the [NETCONF protocol](https://www.rfc-editor.org/rfc/rfc6241).

![](![](https://github.com/Networks-it-uc3m/netconf-sdn-controller/blob/4a477ea4fb024a4ef79ed42aaa6d8f9499adba8f/CCIPS.png))

### Contribution
* SPIRS CCIPS Controller migration from existing standalone python script to an App in ONOS controller
  * SBI interface YANG using RFC9061 with IPsec agents
  * NBI for controlling from external system




