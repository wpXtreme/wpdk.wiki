<table>
<tr>
<td align="center" width="100%">THIS DOCUMENTATION IS A DRAFT - v.1.1.3</td>
</tr>
</table>

### WPDKPreferences

The `WPDKPreferences` class replace the old `WPDKConfiguration` model. The new architecture contains:

#### Models

* `WPDKPreferences`
* `WPDKPreferencesBrach`

#### UI
* `WPDKPreferencesViewController`
* `WPDKPreferencesView`

> The above classes will be available from 1.1.3 WPDK release.

This new architecture make easy to manage the plugin preferences and its UI.

### Models
To make the whole structure clearer and easier to built classes upon, a branch utility class `WPDKPreferencesBranch` has been added. This class is not mandatory, but is could be pretty useful.

