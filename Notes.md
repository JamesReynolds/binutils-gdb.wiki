The following patch sets the symbol type correctly in the loader section - probably. Its not clear whether it is required yet:

```
diff --git a/bfd/xcofflink.c b/bfd/xcofflink.c
index 9140de3e17..048ff5288c 100644
--- a/bfd/xcofflink.c
+++ b/bfd/xcofflink.c
@@ -4247,11 +4247,11 @@ xcoff_link_input_bfd (struct xcoff_final_link_info *flinfo,
            ldsym->l_smtype |= L_EXPORT;
          if ((h->flags & XCOFF_ENTRY) != 0)
            ldsym->l_smtype |= L_ENTRY;
-         if (isymp->n_sclass == C_AIX_WEAKEXT)
+         if (isymp->n_sclass == C_AIX_WEAKEXT || h->root.type == bfd_link_hash_undefweak)
            ldsym->l_smtype |= L_WEAK;
 
          ldsym->l_smclas = aux.x_csect.x_smclas;
-
+               
          if (ldsym->l_ifile == (bfd_size_type) -1)
            ldsym->l_ifile = 0;
          else if (ldsym->l_ifile == 0)
```