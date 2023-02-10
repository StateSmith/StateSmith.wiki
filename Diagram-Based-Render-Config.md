Version 0.7.7 added support for diagram based render config settings as shown below. You can either place a `$RenderConfig` group at the document root (orange group), or directly inside a state machine (blue group). The orange group will apply to both `MySM1` and `MySm2`. The blue RenderConfig group will only apply to `MySm1`.

![image](https://user-images.githubusercontent.com/274012/216792278-cdd0763b-ce76-4a51-bde4-f40d655f1443.png)

Within a `$RenderConfig` group, you can add config options which can be expanded or collapsed.
![image](https://user-images.githubusercontent.com/274012/216792467-fd760cda-5594-47a1-b14c-f876e7537686.png)

Use the same names as you would inside the regular C# config script [like](https://github.com/StateSmith/example-drawio-1/blob/ea74534803cfe5379948ecc287546742f1c76cfd/src/Tutorial1Sm.csx#L57-L74) below

![image](https://user-images.githubusercontent.com/274012/217617052-2f8ded2f-b45e-4727-98ef-5a841b883dca.png)

<br/>
<br/>

Issue: https://github.com/StateSmith/StateSmith/issues/23
