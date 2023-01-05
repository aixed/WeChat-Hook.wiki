
微信的cdn文件上传里面有一个参数filecrc，一开始我以为就是普通的crc32。

但是发现我计算出来的与微信的始终不一致。后来发现是微信的计算方式不一样导致。

这里贴出PC微信的filecrc算法逆向

`unsigned int __cdecl calc_data_crc32(unsigned int a1, unsigned __int8 *a2, unsigned int a3)`
`{`
  `unsigned int v3; // ebx`
  `unsigned int v4; // ecx`
  `unsigned int v5; // edi`
  `unsigned int v6; // eax`
  `int v7; // edx`
  `int v8; // ecx`
  `unsigned __int8 *v10; // esi`
  `int v11; // eax`
  `unsigned int v12; // esi`
  `int v13; // edx`
  `unsigned int v14; // ecx`
  `unsigned int v15; // edi`
  `unsigned int v16; // ecx`
  `unsigned int v17; // edi`
  `unsigned int v18; // ecx`
  `unsigned int v19; // edi`
  `unsigned int v20; // ecx`
  `unsigned int v21; // edi`
  `unsigned int v22; // ecx`
  `unsigned int v23; // edi`
  `unsigned int v24; // ecx`
  `unsigned int v25; // edi`
  `unsigned int v26; // ecx`
  `unsigned int v27; // edi`
  `unsigned int v28; // ecx`
  `unsigned int v29; // edi`
  `unsigned int v30; // ecx`
  `unsigned int v31; // edi`
  `unsigned int v32; // ecx`
  `unsigned int v33; // edi`
  `unsigned int v34; // ecx`
  `unsigned int v35; // edi`
  `unsigned int v36; // ecx`
  `unsigned int v37; // edi`
  `unsigned int v38; // ecx`
  `unsigned int v39; // edi`
  `unsigned int v40; // ecx`
  `unsigned int v41; // edi`
  `unsigned int v42; // ecx`
  `int v43; // eax`
  `unsigned int v44; // edi`
  `unsigned int v45; // edx`
  `unsigned int v46; // ecx`
  `unsigned int v47; // edi`
  `unsigned int v48; // ecx`
  `unsigned int v49; // edi`
  `unsigned int v50; // ecx`
  `unsigned int v51; // edi`
  `unsigned int v52; // ecx`
  `unsigned int v53; // edi`
  `unsigned int v54; // ecx`
  `unsigned int v55; // edi`
  `unsigned int v56; // ecx`
  `unsigned int v57; // edi`
  `unsigned int v58; // ecx`
  `unsigned int v59; // edi`
  `unsigned int v60; // ecx`
  `unsigned int v61; // edi`
  `unsigned int v62; // ecx`
  `unsigned int v63; // edi`
  `unsigned int v64; // ecx`
  `unsigned int v65; // edi`
  `unsigned int v66; // ecx`
  `unsigned int v67; // edi`
  `unsigned int v68; // ecx`
  `unsigned int v69; // edi`
  `unsigned int v70; // ecx`
  `unsigned int v71; // edi`
  `unsigned int v72; // ecx`
  `unsigned int v73; // edi`
  `unsigned int v74; // ecx`
  `int v75; // eax`
  `unsigned int v76; // edi`
  `int v77; // eax`
  `unsigned int v78; // [esp+10h] [ebp+8h]`

  `v3 = a3;`
  `v4 = (unsigned __int16)a1;`
  `v5 = HIWORD(a1);`
  `if ( a3 == 1 )`
  `{`
    `v6 = (unsigned __int16)a1 + *a2;`
    `v7 = v6 - 0xFFF1;`
    `if ( v6 < 0xFFF1 )`
      `v7 = (unsigned __int16)a1 + *a2;`
    `v8 = v7 + v5 - 0xFFF1;`
    `if ( v7 + v5 < 0xFFF1 )`
      `v8 = v7 + v5;`
    `return v7 | (v8 << 16);`
  `}`
  `v10 = a2;`
  `if ( !a2 )`
    `return 1;`
  `if ( a3 >= 0x10 )`
  `{`
    `if ( a3 >= 0x15B0 )`
    `{`
      `v78 = a3 / 0x15B0;`
      `do`
      `{`
        `v3 -= 0x15B0;`
        `v13 = 0x15B;`
        `do`
        `{`
          `v14 = *v10 + v4;`
          `v15 = v14 + v5;`
          `v16 = v10[1] + v14;`
          `v17 = v16 + v15;`
          `v18 = v10[2] + v16;`
          `v19 = v18 + v17;`
          `v20 = v10[3] + v18;`
          `v21 = v20 + v19;`
          `v22 = v10[4] + v20;`
          `v23 = v22 + v21;`
          `v24 = v10[5] + v22;`
          `v25 = v24 + v23;`
          `v26 = v10[6] + v24;`
          `v27 = v26 + v25;`
          `v28 = v10[7] + v26;`
          `v29 = v28 + v27;`
          `v30 = v10[8] + v28;`
          `v31 = v30 + v29;`
          `v32 = v10[9] + v30;`
          `v33 = v32 + v31;`
          `v34 = v10[10] + v32;`
          `v35 = v34 + v33;`
          `v36 = v10[11] + v34;`
          `v37 = v36 + v35;`
          `v38 = v10[12] + v36;`
          `v39 = v38 + v37;`
          `v40 = v10[13] + v38;`
          `v41 = v40 + v39;`
          `v42 = v10[14] + v40;`
          `v43 = v10[15];`
          `v44 = v42 + v41;`
          `v10 += 16;`
          `v4 = v43 + v42;`
          `v5 = v4 + v44;`
          `--v13;`
        `}`
        `while ( v13 );`
        `v4 %= 0xFFF1u;`
        `v5 %= 0xFFF1u;`
        `--v78;`
      `}`
      `while ( v78 );`
      `if ( !v3 )`
        `return v4 | (v5 << 16);`
      `if ( v3 < 0x10 )`
        `goto LABEL_30;`
    `}`
    `v45 = v3 >> 4;`
    `do`
    `{`
      `v3 -= 16;`
      `v46 = *v10 + v4;`
      `v47 = v46 + v5;`
      `v48 = v10[1] + v46;`
      `v49 = v48 + v47;`
      `v50 = v10[2] + v48;`
      `v51 = v50 + v49;`
      `v52 = v10[3] + v50;`
      `v53 = v52 + v51;`
      `v54 = v10[4] + v52;`
      `v55 = v54 + v53;`
      `v56 = v10[5] + v54;`
      `v57 = v56 + v55;`
      `v58 = v10[6] + v56;`
      `v59 = v58 + v57;`
      `v60 = v10[7] + v58;`
      `v61 = v60 + v59;`
      `v62 = v10[8] + v60;`
      `v63 = v62 + v61;`
      `v64 = v10[9] + v62;`
      `v65 = v64 + v63;`
      `v66 = v10[10] + v64;`
      `v67 = v66 + v65;`
      `v68 = v10[11] + v66;`
      `v69 = v68 + v67;`
      `v70 = v10[12] + v68;`
      `v71 = v70 + v69;`
      `v72 = v10[13] + v70;`
      `v73 = v72 + v71;`
      `v74 = v10[14] + v72;`
      `v75 = v10[15];`
      `v76 = v74 + v73;`
      `v10 += 16;`
      `v4 = v75 + v74;`
      `v5 = v4 + v76;`
      `--v45;`
    `}`
    `while ( v45 );`
    `if ( v3 )`
    `{`
`LABEL_30:`
      `do`
      `{`
        `v77 = *v10++;`
        `v4 += v77;`
        `v5 += v4;`
        `--v3;`
      `}`
      `while ( v3 );`
    `}`
    `v4 %= 0xFFF1u;`
    `v5 %= 0xFFF1u;`
    `return v4 | (v5 << 16);`
  `}`
  `if ( a3 )`
  `{`
    `do`
    `{`
      `v11 = *v10++;`
      `v4 += v11;`
      `v5 += v4;`
      `--v3;`
    `}`
    `while ( v3 );`
  `}`
  `v12 = v4 - 0xFFF1;`
  `if ( v4 < 0xFFF1 )`
    `v12 = v4;`
  `return v12 | ((v5 + 15 * (v5 / 0xFFF1)) << 16);`
`}`



​