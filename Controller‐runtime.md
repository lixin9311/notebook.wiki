## Trigger reconciliation manually

```go
func (r *GuestbookReconciler) SetupWithManager(mgr ctrl.Manager) error {
	reconciliationSourceChannel := make(chan event.GenericEvent)
	rawSrc := source.Channel(
		reconciliationSourceChannel,
		&handler.EnqueueRequestForObject{},
	)

	return ctrl.NewControllerManagedBy(mgr).
		For(&webappv1.Guestbook{}).
		WatchesRawSource(rawSrc). // trigger r.Reconcile when a value is received at the reconciliationSourceChannel
		WithEventFilter(predicate.Or(predicate.GenerationChangedPredicate{}, predicate.AnnotationChangedPredicate{}, predicate.LabelChangedPredicate{})).
		Complete(r)
}
```

## Immutable field

Ref: https://kubernetes.io/blog/2022/09/29/enforce-immutability-using-cel/

```go
// +kubebuilder:validation:XValidation:rule="!has(oldSelf.value) || has(self.value)", message="Value is required once set"
type ImmutableSinceFirstWrite struct {
   metav1.TypeMeta   `json:",inline"`
   metav1.ObjectMeta `json:"metadata,omitempty"`

   // +kubebuilder:validation:Optional
   // +kubebuilder:validation:XValidation:rule="self == oldSelf",message="Value is immutable"
   // +kubebuilder:validation:MaxLength=512
   Value string `json:"value"`
}
```