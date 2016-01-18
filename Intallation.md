#Installation instructions for BCID

= Instructions for installing BCID =
BCID is a centralized service for managing user accounts, projects, and connecting to the EZID system.  To that end, one BCID service can run one or many FIMS installations.  If you want to install your own BCID system, then you can use the following instructions.

== Table of Contents for Installation ==

  # Server Requirements
  # BCID Installation
  # Tomcat specific installation instructions
  # Oauth setup to enable other applications to connect to BCID

==1. Server Requirements ==
BCID has been installed and run on CentOS and MacOS.  It should be compatible with any
UNIX operating system.

*Requirements:*
  * mysql database
  * Java > 7
  * Java servlet container: Tomcat, Glassfish, or Jetty

*Reccomendations:*
  * It is strongly recommended to install BCID on port 80 of your server or, at least use port-forwarding (e.g. from iptables from 80 to whatever port your servlet container runs on).

==2. BCID Installation ==
  * Get an EZID account and password and reference your NAAN in the configuration properties file.   See http://nt2.net/ezid for more information

  * Download source code from http://code.google.com/p/bcid

  * Database installation
     * Install mysql on your server of choice
     * Run bcidCreateTables.sql for creating tables and indexes
    NOTE: you MUST have ark:/99999/fk4 as the first dataset!, this can be installed using:
    INSERT INTO datasets (datasets_id,ezidMade,ezidRequest,internalID, resourceType, prefix, users_id) VALUES (1,0,0,uuid(),"http://www.w3.org/2000/01/rdf-schema#Resource",'ark:/99999/fk4',1);

  * Configure properties
    A property file must be configured with settings relative to your environment.  Do this by
    copying bcidsettings.template to bcidsettings.props and change appropriate values

  * Build WAR file using the provided build.xml ANT build file and deploy to your servlet container.  
    * IMPORTANT! Each deployment of BCID should have its own deployment target in the build.xml file.  Multiple deployment targets mean that the interface can be coded however each deployment target wishes which is a big plus.  The downside is is that any javascript/interface changes to the BCID system need to be applied to each system.  Use the special-built deployment target applicable for your installation.

==3. Tomcat specific installation instructions ==
See the following to get setup:
http://tecadmin.net/steps-to-install-tomcat-server-on-centos-rhel/#

More information/autostart on boot, etc:
http://wiki.glitchdata.com/index.php?title=Tomcat_Installation

Getting an application to become root:
http://stackoverflow.com/questions/7276989/howto-set-the-context-path-of-a-web-application-in-tomcat-7-0

BCID should normally be the root service.

Create {TOMCAT_ROOT}/conf/Catalina/localhost/ROOT.xml) with:
{{{
<Context
  docBase="/opt/mywebapps/bcid"
  path="/"
  reloadable="true"
/>
}}}

==4. Oauth setup to enable other applications to connect to BCID ==

See the [oauth Oauth wiki page] for more information about setting the ability to use user accounts on this system.


#Installing Biocode FIMS

**Introduction**

This content is for people wishing to install Biocode-FIMS on their own server.

**Details**

Biocode-FIMS consists of a core set of Java classes and REST services.  Integration with the [http://code.google.com/p/bcid BCID] system is required and developers have a choice of using the [http://biscicol.org/bcid Biocode Commons BCID] installation or installing their own using the [http://code.google.com/p/bcid BCID google code site] which requires purchase of an [http://ezid.cdlib.org/ EZID account].

To run an instance of Biocode-FIMS you will need the following components:

* A unix-based server
  * A java servlet container e.g. Tomcat, Glassfish, Jetty
  * Connection to a BCID service

**Installation and Build**

  * Source code is available on this site via Subversion
  * Building is done via an Ant build file (provided as part of the distribution)
  * a properties file needs to be configured by copying biocode-fims.template to biocode-fims.props (in the root directory of the distribution) 

**Optional Component**
  * A triple-store database connection for storing datasets as RDF triples.  We have tested using [http://jena.apache.org/documentation/serving_data/ Apache Fuseki]

**Additional Installation Instructions**
   * The source contains a sample property file called biocode-fims.template which should be copied to biocode-fims.props  -- you will need to adjust references in this document. 
      * Note that references to URLs should begin with "www" as in www.biscicol.org instead of biscicol.org since some browsers (e.g. Firefox) automatically add the "www" and this changes the session designation and creates problems during logging in.

**Notes**
  * It is recommended ALL service calls in the properties file begin with a "www" in the hostname.  