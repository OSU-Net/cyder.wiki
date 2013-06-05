<table>
    <tr>
        <th> Migration</th> 
        <th>Status</th> 
        <th>Comments</th> 
    </tr>
    <tr>
        <td>Domain</td>
        <td>Done</td>
        <td></td>
    </tr>
    <tr>
        <td>Host -> System & Interface</td>
        <td>In progress</td>
        <td>Testing</td>
    </tr>
    <tr>
        <td>Nameserver -> Nameserver</td>
        <td>Done</td>
        <td></td>
    </tr>
    <tr>
        <td>Pointer -> Pointer</td>
        <td>Done</td>
        <td></td>
    </tr>
    <tr>
        <td>SOA -> SOA</td>
        <td>Done</td>
        <td></td>
    </tr>
    <tr>
        <td>Ranges -> Range</td>
        <td>Done</td>
        <td></td>
    </tr>
    <tr>
        <td>Subnet -> Network </td>
        <td>Done</td>
        <td></td>
    </tr>
    <tr>
        <td>User -> User</td>
        <td>In Progress</td>
        <td></td>
    </tr>
    <tr>
        <td>Vlan -> Vlan </td>
        <td>Done</td>
        <td></td>
    </tr>
    <tr>
        <td>Workgroup -> Workgroup</td>
        <td>Done</td>
        <td></td>
    </tr>
    <tr>
        <td>Zone -> Ctnr </td>
        <td>Done</td>
        <td></td>
    </tr>
    <tr>
        <td>Zone_cname -> Cname </td>
        <td>Done</td>
        <td>CNAMEs migrated independently of Ctnr</td>
    </tr>    <tr>
        <td>Zone_domain -> Ctnr.domain </td>
        <td>Done</td>
        <td></td>
    </tr>
    <tr>
        <td>Zone_mx -> Mx</td>
        <td>Done</td>
        <td>MX records migrated independently of Ctnr</td>
    </tr>
    <tr>
        <td>Zone_range -> Ctnr.range </td>
        <td>Done</td>
        <td></td>
    </tr>
    <tr>
        <td>Zone_user -> Ctnr.user </td>
        <td>In Progress</td>
        <td></td>
    </tr>
    <tr>
        <td>Zone_workgroup -> Ctnr.workgroup </td>
        <td>Done</td>
        <td></td>
    </tr>
</table>
<p>Migration workflow: Migrate DNS objects, then migrate DHCP objects. Ctnrs depend on Domains, so we need to query the database to associate them, but there are only 245 containers so I think it will be OK.

 