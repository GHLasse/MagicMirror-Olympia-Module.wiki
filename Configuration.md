
<table width="100%">
	<!-- why, markdown... -->
	<thead>
		<tr>
			<th>Option</th>
			<th width="100%">Description</th>
		</tr>
	<thead>
	<tbody>
		<tr>
			<td><code>maximumEntries</code></td>
			<td>The maximum number of countries shown.<br>
				<br><b>Possible values:</b> <code>0</code> - <code>240</code>
				<br><b>Default value:</b> <code>8</code>
			</td>
		</tr>
		<tr>
			<td><code>sorting</code></td>
			<td>The way how to sort the countries. Either by gold medals, then silver, then bronze medals or by total number of medals<br>
                                <br><b>Possible values:</b> <code>'traditional'</code> or <code>'total'</code>
				<br><b>Default value:</b> <code>'traditional'</code>
			</td>
		</tr>
                <tr>
			<td><code>interest</code></td>
			<td>Countries of interest as an array. These countries will always be shown if they are found in the API response, even if they don't make it to the top of the ranking.<br>
				<br><b>Default value:</b> <code>['Brazil']</code>
			</td>
		</tr>
		<tr>
			<td><code>showColor</code></td>
			<td>Use coloured images. Set this to <code>false</code> if you want to retain pure grey-scale style on your MM.<br>
				<br><b>Possible values:</b> <code>true</code> or <code>false</code>
				<br><b>Default value:</b> <code>true</code>
			</td>
		</tr>
		<tr>
			<td><code>showMedals</code></td>
			<td>Display an image for gold, silver and bronze medal in the table header.<br>
				<br><b>Possible values:</b> <code>true</code> or <code>false</code>
				<br><b>Default value:</b> <code>true</code>
			</td>
		</tr>
                <tr>
			<td><code>showFlags</code></td>
			<td>Display the flag in front of each country.<br>
				<br><b>Possible values:</b> <code>true</code> or <code>false</code>
				<br><b>Default value:</b> <code>true</code>
			</td>
		</tr>
                <tr>
			<td><code>showCountry</code></td>
			<td>Display the name of the country. You should set either this value or <code>showFlags</code> equal to <code>true</code>. <br>
				<br><b>Possible values:</b> <code>true</code> or <code>false</code>
				<br><b>Default value:</b> <code>true</code>
			</td>
		</tr>
		<tr>
			<td><code>updateInterval</code></td>
			<td>How often does the content needs to be fetched? (Minutes)<br>
				<br><b>Possible values:</b> <code>1</code> - <code>...</code>
				<br><b>Default value:</b> <code>15</code> (15 minutes)
			</td>
		</tr>
		<tr>
			<td><code>animationSpeed</code></td>
			<td>Speed of the update animation. (Seconds)<br>
				<br><b>Possible values:</b><code>0</code> - <code>5000</code>
				<br><b>Default value:</b> <code>3</code> (3 seconds)
			</td>
		</tr>
		<tr>
			<td><code>fade</code></td>
			<td>Fade countries towards end of the list to black. (Gradient)<br>
				<br><b>Possible values:</b> <code>true</code> or <code>false</code>
				<br><b>Default value:</b> <code>true</code>
			</td>
		</tr>
		<tr>
			<td><code>fadePoint</code></td>
			<td>Where to start fade?<br>
				<br><b>Possible values:</b> <code>0</code> (top of the list) - <code>1</code> (bottom of list)
				<br><b>Default value:</b> <code>0.1</code>
			</td>
		</tr>
	</tbody>
</table>