<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">CIFS/Kerberos Mount Failure on Domain-Joined Linux VMs</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Environment</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Domain:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">CAPSTONE01.LOCAL</code></li>
<li class="whitespace-normal break-words pl-2"><strong>File Server:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">file01-capstone.capstone01.local</code></li>
<li class="whitespace-normal break-words pl-2"><strong>Affected:</strong> Multiple Linux VMs joined via <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">realm join</code></li>
<li class="whitespace-normal break-words pl-2"><strong>Auth Method:</strong> Kerberos (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">sec=krb5</code>)</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Symptoms</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">mount error(13): Permission denied</code> on all CIFS mounts</li>
<li class="whitespace-normal break-words pl-2">Kernel logs showing <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">STATUS_LOGON_FAILURE (0xc000006d)</code></li>
<li class="whitespace-normal break-words pl-2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">cifs_mount failed w/return code = -13</code></li>
<li class="whitespace-normal break-words pl-2">Automated mount script (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">check-mount.sh</code>) reporting all mounts failed at boot and on cron runs</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">What Was Ruled Out</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Kerberos tickets were valid and being obtained successfully</li>
<li class="whitespace-normal break-words pl-2">Time sync was confirmed (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">timedatectl</code> showing synchronized, skew ~0s)</li>
<li class="whitespace-normal break-words pl-2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">krb5.conf</code> was correctly configured pointing to the right KDC</li>
<li class="whitespace-normal break-words pl-2">CIFS SPNs existed in Active Directory for the affected machine accounts</li>
<li class="whitespace-normal break-words pl-2">Network connectivity to KDC port 88 was confirmed</li>
<li class="whitespace-normal break-words pl-2">The <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">fstab</code> entries were correctly formatted with <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">sec=krb5,cruid=0,vers=3.1.1</code></li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Root Cause</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Comparing the one <strong>working VM</strong> against all broken VMs revealed:</p>
<div class="overflow-x-auto w-full px-2 mb-6">
  | Working VM | Broken VMs
-- | -- | --
CIFS/ entries in keytab | ✅ 4 entries | ❌ None
ldap_sasl_authid in sssd.conf | ❌ Not present | ✅ Set to machine account short name
KVNO | 6 | 2–3

</div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">The <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">ldap_sasl_authid</code> setting in <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">/etc/sssd/sssd.conf</code> caused <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">realm join</code> to generate an incomplete keytab — missing all <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">CIFS/</code> SPNs. Without these entries, the machine account could obtain a Kerberos TGT and even a CIFS service ticket, but the file server rejected the session during mutual authentication because the client keytab had no CIFS principal to complete the exchange with.</p><!--EndFragment-->
</body>
</html>