##Introduction

This content is for people wishing to include Biocode-FIMS in their java app.

##Details

Biocode-FIMS consists of a core set of Java classes and REST services. Biocode-FIMS requires purchase of an [http://ezid.cdlib.org/ EZID account].

To run an instance of Biocode-FIMS you will need the following components:

  * A unix-based server
  * mysql database
     * Install mysql on your server of choice
     * Run fimsCreateTables.sql for creating tables and indexes
    NOTE: you MUST have ark:/99999/fk4 as the first dataset!, this can be installed using:
    INSERT INTO datasets (datasets_id,ezidMade,ezidRequest,internalID, resourceType, prefix, users_id) VALUES (1,0,0,uuid(),"http://www.w3.org/2000/01/rdf-schema#Resource",'ark:/99999/fk4',1);
  * Java > 7
  * Get an EZID account and password and reference your NAAN in the configuration properties file.   See http://nt2.net/ezid for more information

##Installation and Build

  * Source code is available on this site
  * Building is done via an Ant build file (provided as part of the distribution)
  * This repo is a jar file to be included in your project.

##Optional Component
  * A triple-store database connection for storing datasets as RDF triples.  We have tested using [http://jena.apache.org/documentation/serving_data/ Apache Fuseki]. You can get the code at [https://github.com/biocodellc/biocode-fims-fuseki]

##Additional Installation Instructions
   * You will need to include a properties file. There is an template file included in this repo. 
   * Note that references to URLs should begin with "www" as in www.biscicol.org instead of biscicol.org since some browsers (e.g. Firefox) automatically add the "www" and this changes the session designation and creates problems during logging in.

##Notes
  * It is recommended ALL service calls in the properties file begin with a "www" in the hostname.  