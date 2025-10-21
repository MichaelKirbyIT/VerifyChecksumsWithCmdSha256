<h1>Verifying Checksums using cmd and sha256 hashing algorithm</h1>

<h2>Description</h2>
Verify integrity of a file by compairing its checksum to the origional files checksum<br />
<ul>
  <li>Creates two files with sha256 hash values</li>
  <li>Compairs two hash values to verify integrity </li>
</ul>
<br />


<h2>Languages and Utilities Used</h2>

- <b>Command Line</b> 

<h2>Environments Used </h2>

- <b>Windows 10, cmd</b>

<h2>Program walk-through:</h2>

<h3>Part 1: Verify the checksums are in the file
</h3>

<img src="https://i.imgur.com/Qyufvne.png" height="80%" width="80%" alt="File and Directory Details"/>

<p>
In this demonstration: Verifys file contents, converts file contents to checksum using sha256 hashing algorithm.<br />
  <ul> 
    <li>ls displays the names and files of the current directory</li>
      <li>cat file1.txt, cat file2.txt displays the file contents</li>
  </ul>
</p>

<br />

<img src="https://i.imgur.com/gPLgjCD.png" height="80%" width="80%" alt="File Permissions Example 1"/>
<p>
The next section in this demonstration: <br />
  <ul> 
    <li>Converts the file contents to a checksum using sha256 hashing algorithm</li>
      <li>Creates two new files to store the checksum in</li>
          <li>Uses cat to verify the checksums are in the new files</li>
  </ul>
</p>

<img src="https://i.imgur.com/PqaqqY6.png" height="80%" width="80%" alt="File Permissions Example 1"/>
<p>
In the final section of this demonstration: <br />
  <ul> 
    <li>Compares the two checksum files to see if there are any differences in the checksums</li>
  </ul>
</p>


<h3>Summary</h3>

<p>In order to verify the integrity of a file, could be a application, update, backup image, you need to verify that the contents in the file are not corrupt or tampered with during transmission or storage. In this simple example, I viewed the contents of two files, ran the contents through sha256 hashing algorithm and saved the checksums produced by the algorithm to a new file. I then compared the two checksum files against eachother to tell if there were any differences in the checksums.</p>
