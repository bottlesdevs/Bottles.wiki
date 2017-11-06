First of all, consider using the one provided by your system's repositories.  
Installing third-party repository, though verified, is dangerous and could compromise your system.

If your system is **64 bit**, enable **32 bit** architecture (if you haven't already):  
```
sudo dpkg --add-architecture i386 
```  
if you have not already installed `software-properties-common`, install it (elementary does not recommend this, be careful, I'm not responsable for what you do):
```
sudo apt install software-properties-common
```  
add WineHQ repository:
```
wget -nc https://dl.winehq.org/wine-builds/Release.key
sudo apt-key add Release.key
sudo apt-add-repository https://dl.winehq.org/wine-builds/ubuntu/
sudo apt-get update
```
Now choose which version (branch) of Wine to install:
<table><tbody><tr>
<th>Stable branch</th>
<td>(Recommended) The latest stable version of Wine.</td>
<td><pre>sudo apt install --install-recommends winehq-stable</pre></td>
</tr><tr>
<th>Development branch</th>
<td>Potentially damaging, it contains all the latest experimental features. It is Wine's most up-to-date branch.</td>
<td><pre>sudo apt install --install-recommends winehq-devel</pre></td>
</tr><tr>
<th>Staging branch</th>
<td>Wine Version optimized for applications that use intensive DirectX (like games).</td>
<td><pre>sudo apt install --install-recommends winehq-staging</pre></td>
</tr></tbody></table>