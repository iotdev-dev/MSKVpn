[Русский](route-tester.md) · **English** · [Administrator guide](guide.en.md) · [Server upgrade](server-upgrade.en.md) · [MSKVpn](../README.en.md)

# Compare exits and verify the route to a website

In the **MSKVpn Server 2.0.76** web console, open **Routes → Route check**. The **Compare exits** panel is at the top of the page. The controller checks the site over IPv4 through the exits you select. **Comparing exits leaves your routes unchanged.** If you only need the results, stop after step 2.

This example routes one hostname through a regional node for a single test subscription. You’ll need a device connected under that subscription and an available node. Replace `example.org` with a public hostname that has no dedicated rule yet.

## 1. Run a comparison

1. Enter `example.org` in **Domain, URL or IPv4**. Select **Website · HTTPS** to check a website.
2. Under **Rule scope**, select your test subscription by name. Use **All subscriptions** for a global rule.
3. Expand **Exits to compare**. Select **Central server** and the node you want to test. You can select one to three exits at a time.
4. Click **Compare**. Wait for **Comparison complete. Routes unchanged.** Click **Stop** to interrupt a running test.

| Mode | What the controller checks |
|---|---|
| **Website · HTTPS** | Validates the certificate and requests the site root on port 443. For `https://example.org/news?page=2`, it checks only `https://example.org/`. It does not follow redirects or inspect page content. |
| **Service · TCP** | Opens a TCP connection. A public IPv4 address without a hostname supports only TCP on port 443. A successful connection alone does not confirm that the application works. |

Use a public hostname. Leave out passwords and personal links. DNS servers and the site can see the requests. The tester excludes IPv6 and local addresses.

## 2. Read the results

Check **Success** and **Access** before comparing latency. To recommend an exit, the tester must confirm the path and get five successful responses for each IP tested.

Suppose the controller gets 5 out of 5 responses at a median of 80 ms through its own exit and 3 out of 5 at 40 ms through a node for the same IP. The controller’s exit was more reliable in this example. Only successful attempts count toward the latency figure.

- **First byte** includes the TCP and TLS handshakes. DNS time appears separately. For multiple IPs, the table shows the highest of the per-address medians.
- Open **Measurement details** to inspect each IP. HTTP 403 means the site refused access. That response alone does not establish why.
- If a site has multiple IPs, check how many the tester covered. **All addresses (up to 3)** covers at most three IPv4 addresses. Selecting another IP under **DNS addresses** starts a new series. If the results differ across addresses, check the IP your device uses first.

## 3. Prepare a rule for one subscription

Continue if the node performed well and you want to change the route.

1. Select the node in the table. Under **What to include in the rule**, choose **Exact domain** for `example.org`. This condition excludes other hostnames, including `www.example.org`. GeoSite and GeoIP conditions may cover many sites. An IP rule also affects other sites sharing that address.
2. In the **Route** panel, check the subscription under **For**. Under **Action**, select **New personal rule**. Enter a unique name such as `Website test`. Set **Position** to **Last in list** to start.
3. Compare **At test time** with **After change**. The latter should show the intended rule and node. Subscription rules take precedence over shared rules. The first match in each list wins. If another rule already covers the hostname, review the order and conditions before applying.
4. Click **Add to draft**. In the subscription editor, click **Check routes**. Review any overlaps, then click **Apply routes**. For a linked device, look for **Subscription routes applied.**

> [!IMPORTANT]
> The rule covers **all ports and protocols** for matching destinations. If the specific node you selected becomes unavailable, traffic matching this rule is blocked.

**If the condition already exists**, **Open rule** takes you to the existing entry. When changing exits, review **Move only this condition** carefully. Applying the change removes the original rule if it has no conditions left. For a trial run, it’s simpler to use a different hostname.

**If everyone needs the rule**, choose **All subscriptions** in step 1. For an exact hostname, you can enable **Refresh IPs from DNS**. Once you apply the changes, the controller adds the name to the background refresh list without a restart. **Add to draft** opens **Routes → Rules**. Under **Draft check**, enter the hostname, click **Check draft** and review all changes before clicking **Apply routes**.

## 4. Verify the exit on the device

1. In **Routes → Route check**, scroll down to **Actual subscription route**. Select the same subscription, enter the hostname or IPv4 address and click **Check route**. The result uses the controller’s routing rules and DNS cache.
2. Open **Subscriptions → Subscription actions → Activity**. Keep the dialog open and start a **new connection** to the site on the connected device.
3. Find the destination under **VPN traffic**. Check **Exit**, **Sent** and **Last seen, MSK**. The table covers the last 45 seconds of observation. Verify on the device itself that the page loaded.

If the exit differs, check which IP the device received, whether it uses the controller’s DNS and whether the application sends traffic through the VPN. Browser DNS settings, client exclusions and existing connections can explain differences.

## 5. Undo the test change

- **Before applying**, close the subscription editor and choose **Discard and close**. For a global draft, **Discard changes** resets the entire draft, including other unsaved edits.
- **After applying**, open **Subscriptions → Subscription actions → Subscription routes**. Expand the `Website test` rule you created and click **×** (**Delete rule**). Click **Check routes**, then **Apply routes**. If you changed an existing rule, restore its previous exit, conditions and position while preserving the other entries.

Repeat step 4 with a new connection and compare the exit with the original one.
