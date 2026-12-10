# sustainability-keyword-mapping Reference

SDG identifying keywords for sdg labelling

## Purpose

The sustainability keywords mapping  provides the means for relating information objects to the UN Sustainable Development Goals (SDG). These keywords are used to prime the [indexing system](https://github.com/sustainability-zhaw/sdg-indexer) of the [SDG-Dashboard](https://github.com/sustainability-zhaw/sustainability-dashboard).

## Organisation

The keywords are organised per SDG. For each SDG there is one Excel-Spreadsheet in the `data/sdgs`-folder. Each Spreadsheet must meet three requirements:

- It is named as `SDG#.xlsx`, where `#` refers to the number of the corresponding SDG. 
- It has one worksheet with the same name as the file (without the file extension).
- The keyword worksheet contains a table with three columns per language:
  - `keyword_LG`
  - `required_context_LG`
  - `forbidden_context_LG`
  
**Important** Using any other column names will lead to system errors for the related files. 
  
`LG` in the column name is a placeholder for the two character language code. The system allows the following languages:

- `de` - for German
- `en` - for English
- `fr` - for French
- `it` - for Italian

It is possible to use other two chacter language-codes. These languages are ignored by the dashboard. However, the indexer will try to on them.

The spreadsheets are organised to keep the related keywords aligned in one row. However, a keyword definition for just one of the languages is valid. 

A indexing term consists of the three fields, of which the `keyword` is **required**. If no `keyword` is provided, the indexer will ignore the other two fields. This will not lead to errors. 

`keywords` are handled as is. I.e., all words provided are required to be present in the provided order to match the record. **Important** The indexer  verifies the exact order of the provided terms, while the index term editor *does not* (so far).

The `required_context` is used to force that the terms listed here MUST be also present in the record to match.

The `forbidden_context` works exactly oposite: the provided term MUST not be present to count for a match. 

Both fields MAY contain a comma separated list of terms. These terms are expanded into individual matching terms. Each individual term in these fileds is considered as is (same concept as in `keyword`).

**Important** Sometimes some languages have multiple forms of spelling for the same keyword, while others do not. In such cases, only the keyword for the langauge with the differen spelling is repeated. If the translation is always the same in other languages, then the respective fields SHOULD NOT be repeated. Otherwise, the same keyword appears multiple times for a language. 

For English, each term is internally duplicated for UK and US-spelling. In the worst case this leads nine internal matches. These remain internal and are exposed as the same index term, so it is not needed to focus on the particular spelling. However, the indexer will not account for mixed uses of the spelling within the same record!

This repo has **no functional component**. All files under any ˋsrcˋ or ˋarchˋ-folder are tagged for removal.

## Keyword Syntax

| Keyword | Result |
| :--- | :--- |
| `sustain` | Matches `sustain` anywhere in the record, such as in "un**sustain**able". |
| `sustain goal` | Matches that `sustain` is followed by `goal` appear anywhere in the record. There might be an arbitrary number of (or `0`) symbols between the terms. Think of this as a syntactical **AND** operator. |
| `sustain, goal` | Matches `sustain` or `goal` anywhere in the record, independently from each other. This matches if one of them is found. Think of this as an syntactical **OR** operator. |
| `"sustainabilty goal` | Matches the sequence **exactly**. This would match "un**sustainability goal**s". |
| `" sustainability goal` | Matches the exact phrase `sustainability goal`. The leading space stands for the word boundary. This does not match "unsustainability goals" but "UN **sustainability goal**s" and "UN **sustainability goal** 16". |
| `" sustainability goal "` | Matches the **exact phrase with word boundaries** on both sides. This does not match "unsustainability goals" and "UN sustainability goals" but "UN **sustainability goal** 16". |

- All double or multiple occurring white spaces or tabs are compressed into a single white space, both in the terms as in the records.
- All leading whitespaces are ignored, unless they are behind a quote. 
- Capitalisation is ignored. 
- Word boundaries match leading or trailing whitespaces and dashes, beginning or end of the record, beginning or end of a line, ending in a non-character symbol.

The indexer uses basic stemming for identifying plurals, however this is not always unreliable. 

The comma operator will create multiple matching terms, internally. 

## Usage

This repo updates the index terms in the dashboard everytime a spreadsheet changes on the main branch. The new terms are automatically loaded via [the webhook service](https://github.com/sustainability-zhaw/keyword-webhook).

## Limitations

The matching terms generated by the spreadsheets will generate  tripplets of exactly one term per field. It is not possible to use more complex queries for specifying matching requirements.

## Historical Information

> Everything below this section is due for removal!

The mapping process runs in a Docker container and is deployed locally in a web browser on port `80`.

The mapping process is embedded into a docker container that is designed to be hosted *behind* a reverse proxy server. That proxy server maintains authentication and SSL-Termination. Neverthless in the current version the docker container will run on a user local docker installation. Therefore several installation steps are necessary and are discussed further down in this document.

No user interface is implemented. Instead, all setup commands are executed via the command line in a terminal program.

## Development environment

Only experienced developers should use these two commend, since they rebuild the whole container und provide it on the users local machoine. 
In order to run the sdg mapping service there is NO need to change anything on the folder structure or on the code!

```
docker buildx build --platform linux/amd64,linux/arm64 -t ghcr.io/sustainability-zhaw/sdg-validation:latest --push .
docker pull ghcr.io/sustainability-zhaw/sdg-validation:latest
```

## Windows Setup

### Docker installation, if not yet installed
Go to the docker install webpage and download **Docker Desktop for Window** by clicking on it
``` 
docs.docker.com/desktop/install/windows-install
```
Double-click the downloaded file `Docker Desktop Installer.exe` and `Run`.
Agree to use WLS 2 instead of Hyper-V and `Add shortcut to desktop` when prompted.
After successful installation, the laptop must be restarted. Confirm the prompt.
After rebooting you should see Docker Desktop Icon.
You might see several Windiows Error prompts. Follow them and accept the proposed actions.

## Starting the SDG mapping service
The SDG mapping service is started with the following command. The --rm parameter tells Docker that the service, which is visible in the Docker desktop as a container, will be removed after exposing the mapping results and must be restarted for another mapping run.
```
docker run --rm -d -p 80:8000 --name sdgmapping ghcr.io/sustainability-zhaw/sdg-validation:latest
```
The second way to start the SDG mapping service is from Docker Desktop. Select `Images` in the left vertical bar of Docker Desktop and select the row with the image you want to create a container from. On the right side of the selected row, you will see a blue button named `Run`. Click on it and expand the `Optional settings`. Enter a suitable container name and type `80` as `host port`. To verify that the container is running, switch from `Images` to `Containers`. You should see a container with the chosen name running on port 80 and specifying a time in the `Started` field.

## API endpoints
The following api endpoints are currentl available:
#### Checking communication and data access
Open a browser window and type `http://localhost/test`.
You should see the following message: 
```
[ "code preparation succeded: wd = /usr"]
```
#### Retrieve the list of priors, included posteriors and excluded posteriors of a particular SDG
Open a browser window and enter your command based on this common command: `http://localhost/get_single_sdg?sdg=(1:16)&lang=(E,D,F,I)`.

For example, if you type: `http://localhost/get_single_sdg?sdg=2&lang=E` you should get:
```
[{"E1":"smallholder","E2":"farm,forestry,pastoral,agriculture,fishery,food producer*"},{"E1":"land tenure rights","E2":"farm,forestry,pastoral,agriculture,fishery,food producer*"} ...]
```

#### Retrieve the list of documents found in the Digital Collection per language 
Open a browser window and type `http://localhost/get_docs_per_language`
You should see a message similar to: 
```
[{"language":"de","n":13520},{"language":"en","n":9571},{"language":"fr","n":163},{"language":"other","n":73},{"language":"it","n":42},{"language":"de; fr","n":41},{"language":"de; en","n":30},{"language":"fi","n":14},{"language":"de; fr; it","n":8},{"language":"es","n":5},{"language":"en; de","n":3},{"language":"de; en; fr; it","n":2},{"language":"en; other","n":2},{"language":"pl","n":2},{"language":"de; en; es","n":1},{"language":"de; en; fr","n":1},{"language":"de; it","n":1},{"language":"fr; en","n":1},{"language":"zh","n":1}]
```

#### Retrieve the list of documents mapped to a given sgd
Since this is the main routine of this API, it is described in detail later in the chapter: "Running the SDG Mapping Service".

## Run the SDG mapping service
Open a browser window and type 'http://localhost/dc_mapping?sdg=(1:16)&lang=(E,D,F,I)'.
`sdg` is a number from 1 to 16, which stands for the corresponding SDG
`lang` is either `E` for English, `D` for German, `F` for French or `I` for Italien.
If you enter only 'http://localhost/dc_mapping`, the default is `sdg=1` and `lang=E`.

### SDG keyword definition format
The easiest way is to edit the sdg keyword list in Excel.
The first column is reserved for the index. Each language uses 3 columns: `Prior, Posterior included, Posterior excluded`. This means that for all four languages `E,D,F,I` and in that order a total of 12 columns are used. Together with the index this makes 13 columns. Empty columns, e.g. if no `Posterior excluded` is defined, this empty column must be added anyway. Regardless of which columns are occupied or not, the total of 13 columns must always be present in the specified order.

## Keyword definition
Keywords are divided into three categories: Priors, Including and Excluding Posteriors. They are combined per prior into one csv. record for each prior. For example, `vulnerable;housh*,group*;mental illness` and reads as follows: Searches for all text passages containing `vulnerable` and either words beginning with `house`(e.g. household) or with `group`(e.g. groups) which do NOT contain mental illness.
### Prior
A prior is always a non-empty string, e.g. `vulnerable`. 

### Including Posteriors
Inclusive posteriors include a string in which the individual terms are separated by a comma and can be written as a regular expression, e.g. `housh*, group*`. In the query logic the comma is replaced by an OR.  If no inclusive posterior is applied, the field must be EMPTY.  

#### Excluding posterior
Excluding posteriors include a string in which the individual terms are also separated by a comma and can be written as a regular expression, e.g. `mental illness, stud*`. In the query logic the comma is replaced by an OR. If no inclusive posterior is applied, the field must be EMPTY.    

### Query result
A query returns 0 to n results. Each found prior-posterior combination returns a record with the following attributes: `handle` is the link to the original complete record; `authors` returns all authors involved in the document; `for_data_analysis` is a summarized text field consisting of title, summary and description"; `doc_id` represents the xth record, related to the imported raw data; `sdgX` defines the corresponding SDG with the Nmmer X(1-16) and returns the found keywords. The entire keyword set is displayed, regardless of the combination in which the posteriors contained in it were made. 
```
{
"handle": "https://digitalcollection.zhaw.ch/handle/11475/20957",
"authors": "Meyer, Julia",
"for_data_analysis": "Outreach and performance of microfinance institutions : the importance of portfolio yield; 
Microfinance; Financial return; Outreach; Operating expense; Portfolio yield;  Banken; In this paper, we examine 
the interaction between social outreach and financial return in microfinance. Running multivariate regression 
models and using , observations of microfinance institutions between  and , we find strong evidence suggesting 
that institutions with more social engagement – in terms of outreach to the poor – earn higher portfolio yields. 
We also find that measures of outreach are associated with increased operating expenses. As return figures are 
influenced by both costs and yield, and because both increase to a similar degree with the depth of outreach, 
these two effects lead to a zero sum result on return measures. This finding could explain why existing studies 
assessing the interaction between social outreach and different measures of financial performance in microfinance 
(such as return on assets/equity, operating expenses, operational self-sufficiency) have not produced consistent results.",
"doc_id": 1076,
"sdg1": [
{
"prior": "financial",
"posterior": "aid,poverty,poor,north-south divide,development,empowerment",
"posteriorNOT": "NA"
},
{
"prior": "micro?financ*"
}
],
"distinct": 2,
"counts": 8
}
```

## Development 

The development environment mounts the frontend code into a caddy container. 

```
docker run --rm -d --network proxynetwork --name devcaddy multimico/caddyhelper:latest
docker exec -it devcaddy /bin/bash
```
